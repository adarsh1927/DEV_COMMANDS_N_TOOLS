# DEV_COMMANDS_N_TOOLS
Use full dev commands and tools
---
***

## PRINT WHOLE PROJECT IN MD FILE
Save the entire structure, including the **Directory Tree** and **File Content**, in a **Markdown** file so you can easily chat with Cloude, Gemini, or ChatGPT without manually pasting files.  
Open Terminal/PowerShell in the location of the project or any desired child directory, copy and paste the whole set of commands/script and press enter.  

### WINDOWS:
#### GIT Bash
Git Bash is an excellent tool for running Linux commands on Windows.  
You just need to put tree.exe inside C:\Program Files\Git\usr\bin.  
Download from here **[GnuWin32 Tree for Windows](https://sourceforge.net/projects/gnuwin32/files/tree/1.5.2.2/tree-1.5.2.2-bin.zip/download)**.  
Inside the ZIP, navigate into the **`bin`** folder and copy tree.exe and paste it in C:\Program Files\Git\usr\bin    
Close and reopen GIT Bash if it is open currently.  
Open git bash, paste this directly into it:-
```bash
#!/bin/bash

# --- Configuration ---
OUTPUT_FILE="whole_project_structure.md"

# 1. Exclude specific directories/files ONLY from the project root
ROOT_EXCLUDE_ARRAY=( 
    ".git" 
    ".vscode" 
    "$OUTPUT_FILE" # Always exclude the output file itself
    "export.md"
)

# 2. NEW: Exclude any directory that matches these names, ANYWHERE in the project
PATTERN_EXCLUDE_ARRAY=(
    "node_modules"
    "dist"
    "build"
    "coverage"
    "__pycache__" # Example for Python projects
)

# 3. Exclude files with these extensions from being read
BINARY_EXTENSIONS=( "png" "jpg" "jpeg" "gif" "ico" "svg" "webp" "woff" "woff2" "ttf" "eot" "otf" "pdf" "zip" "gz" "tar" "rar" "exe" "dll" "so" "a" "lib" "jar" )

# --- Dynamically build exclusion patterns ---

# For 'tree', both root and pattern exclusions work the same way
COMBINED_TREE_EXCLUDES=("${ROOT_EXCLUDE_ARRAY[@]}" "${PATTERN_EXCLUDE_ARRAY[@]}")
TREE_EXCLUDE_PATTERN=""
for item in "${COMBINED_TREE_EXCLUDES[@]}"; do
    TREE_EXCLUDE_PATTERN+="$item|"
done
TREE_EXCLUDE_PATTERN=${TREE_EXCLUDE_PATTERN%|}

# For 'find', we build the two types of rules separately
ROOT_FIND_ARGS=()
for item in "${ROOT_EXCLUDE_ARRAY[@]}"; do
    ROOT_FIND_ARGS+=(-o -path "./$item")
done

PATTERN_FIND_ARGS=()
for item in "${PATTERN_EXCLUDE_ARRAY[@]}"; do
    # Use -name to match the directory name anywhere
    PATTERN_FIND_ARGS+=(-o -name "$item")
done

# Combine all directory exclusion rules for 'find'
COMBINED_FIND_ARGS=("${ROOT_FIND_ARGS[@]}" "${PATTERN_FIND_ARGS[@]}")
COMBINED_FIND_ARGS=("${COMBINED_FIND_ARGS[@]:1}") # Remove the initial '-o'

# Build binary exclusion rules as before
BINARY_EXCLUDE_ARGS=()
for ext in "${BINARY_EXTENSIONS[@]}"; do
    BINARY_EXCLUDE_ARGS+=(-o -iname "*.$ext")
done
BINARY_EXCLUDE_ARGS=("${BINARY_EXCLUDE_ARGS[@]:1}")

# --- Script ---
{
    echo "# Project Structure"
    echo ""
    echo "\`\`\`"
    tree -aF -I "$TREE_EXCLUDE_PATTERN"
    echo "\`\`\`"
    echo ""
    echo "# File Contents"

    # Use the new combined rules to prune directories, then filter out binaries
    find . \( "${COMBINED_FIND_ARGS[@]}" \) -prune -o -type f -not \( "${BINARY_EXCLUDE_ARGS[@]}" \) -print | while IFS= read -r file; do
        relativePath=$(echo "$file" | sed 's|^\./||')
        extension="${relativePath##*.}"
        if [[ "$relativePath" == "$extension" ]]; then extension="text"; fi
        
        echo "---"
        echo "File: $relativePath"
        echo "---"
        echo ""
        echo "\`\`\`$extension"
        cat "$file"
        echo ""
        echo "\`\`\`"
        echo ""
    done
} | iconv -c -f "$(locale charmap)" -t "UTF-8" > "$OUTPUT_FILE"

echo "✅ Project successfully exported to '$OUTPUT_FILE' (patterns and binaries ignored)."
```
#### PowerShell
1. Save this file in Notepad (do not use any fancy editor, use a raw text editor like Notepad).
2. Copy and paste the script below in Notepad and save it as export.ps1 in your project directory or any desired child directory.
3. Open PowerShell
4. Run command `cd your_project_or_desired_directory` in PowerShell
5. Again, run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`
6. Then run `.\export.ps1`
You will get the file whole_project_structure.ps1, change its extension to md or just change the line of script below $outputFile = 'whole_project_structure.md'.

```POWERSHELL (paste this in notepad)
# --- Configuration ---
$outputFile = 'whole_project_structure.md'
$excludeDirs = @('node_modules', '.git', '.vscode', 'dist', 'build', 'coverage')
$maxDepth = 15

# --- Script ---
# Start with a clean file
Clear-Content $outputFile -ErrorAction SilentlyContinue

# --- Part 1: Get and Filter All Items (The Robust Way) ---

# First, get ALL items recursively. We will filter them manually.
$allPotentialItems = Get-ChildItem -Path . -Recurse -Depth $maxDepth | Where-Object { $_.Name -ne $outputFile }

# Now, use a powerful Where-Object filter on the FULL PATH of each item.
$finalFilteredItems = $allPotentialItems | Where-Object {
    $item = $_
    # The '$isMatch' variable will track if the current item's path matches any exclude pattern.
    $isMatch = $false
    foreach ($excludeDir in $excludeDirs) {
        # Check if the full path contains the directory name surrounded by backslashes.
        # This is the most reliable way to check for a directory in a path.
        if ($item.FullName -like "*\$excludeDir\*") {
            $isMatch = $true
            break # Found a match, no need to check other directories.
        }
    }
    # This is the core of the logic: only keep items where a match was NOT found.
    -not $isMatch
}

# --- Part 2: Build the Tree from the CLEAN list ---

$treeLines = @()
$treeLines += '# Project Structure'
$treeLines += ''
$treeLines += '```'

foreach ($item in $finalFilteredItems) {
    $depth = $item.FullName.Split([System.IO.Path]::DirectorySeparatorChar).Count - $PWD.Path.Split([System.IO.Path]::DirectorySeparatorChar).Count
    
    $indentation = ''
    if ($depth -gt 1) {
        for ($i = 1; $i -lt $depth; $i++) {
            $indentation += '    '
        }
    }
    
    $prefix = ''
    if ($item.PSIsContainer) {
        $prefix = '[Dir]  '
    } else {
        $prefix = '[File] '
    }

    $treeLines += ($indentation + $prefix + $item.Name)
}

$treeLines += '```'
$treeLines += ''
$treeLines += '# File Contents'

Add-Content -Path $outputFile -Value $treeLines

# --- Part 3: Append File Contents from the CLEAN list ---

# We filter again for files only, but from our already-clean list.
$filesToProcess = $finalFilteredItems | Where-Object { -not $_.PSIsContainer }

foreach ($file in $filesToProcess) {
    $relativePath = $file.FullName.Replace($PWD.Path + '\', '')
    $extension = $file.Extension.TrimStart('.')
    
    if ([string]::IsNullOrEmpty($extension)) {
        $extension = 'text'
    }
    
    $fileContent = @()
    $fileContent += '---'
    $fileContent += ('File: ' + $relativePath)
    $fileContent += '---'
    $fileContent += ''
    $fileContent += ('```' + $extension)
    $fileContent += (Get-Content -Path $file.FullName -Raw)
    $fileContent += '```'
    $fileContent += ''
    
    Add-Content -Path $outputFile -Value $fileContent
}

Write-Host "SUCCESS: Project exported to '$outputFile'."
```

### Linux:

```bash
#!/bin/bash

# --- Configuration ---
OUTPUT_FILE="whole_project_structure.md"

# 1. Exclude specific directories/files ONLY from the project root
ROOT_EXCLUDE_ARRAY=( 
    ".git" 
    ".vscode" 
    "$OUTPUT_FILE" # Always exclude the output file itself
    "export.md"
)

# 2. NEW: Exclude any directory that matches these names, ANYWHERE in the project
PATTERN_EXCLUDE_ARRAY=(
    "node_modules"
    "dist"
    "build"
    "coverage"
    "__pycache__" # Example for Python projects
)

# 3. Exclude files with these extensions from being read
BINARY_EXTENSIONS=( "png" "jpg" "jpeg" "gif" "ico" "svg" "webp" "woff" "woff2" "ttf" "eot" "otf" "pdf" "zip" "gz" "tar" "rar" "exe" "dll" "so" "a" "lib" "jar" )

# --- Dynamically build exclusion patterns ---

# For 'tree', both root and pattern exclusions work the same way
COMBINED_TREE_EXCLUDES=("${ROOT_EXCLUDE_ARRAY[@]}" "${PATTERN_EXCLUDE_ARRAY[@]}")
TREE_EXCLUDE_PATTERN=""
for item in "${COMBINED_TREE_EXCLUDES[@]}"; do
    TREE_EXCLUDE_PATTERN+="$item|"
done
TREE_EXCLUDE_PATTERN=${TREE_EXCLUDE_PATTERN%|}

# For 'find', we build the two types of rules separately
ROOT_FIND_ARGS=()
for item in "${ROOT_EXCLUDE_ARRAY[@]}"; do
    ROOT_FIND_ARGS+=(-o -path "./$item")
done

PATTERN_FIND_ARGS=()
for item in "${PATTERN_EXCLUDE_ARRAY[@]}"; do
    # Use -name to match the directory name anywhere
    PATTERN_FIND_ARGS+=(-o -name "$item")
done

# Combine all directory exclusion rules for 'find'
COMBINED_FIND_ARGS=("${ROOT_FIND_ARGS[@]}" "${PATTERN_FIND_ARGS[@]}")
COMBINED_FIND_ARGS=("${COMBINED_FIND_ARGS[@]:1}") # Remove the initial '-o'

# Build binary exclusion rules as before
BINARY_EXCLUDE_ARGS=()
for ext in "${BINARY_EXTENSIONS[@]}"; do
    BINARY_EXCLUDE_ARGS+=(-o -iname "*.$ext")
done
BINARY_EXCLUDE_ARGS=("${BINARY_EXCLUDE_ARGS[@]:1}")

# --- Script ---

# 1. Create the file header and the clean directory tree
{
    echo "# Project Structure"
    echo ""
    echo "\`\`\`"
    # Use the native Linux 'tree' command with the --prune flag for clarity
    tree -aF --prune -I "$TREE_EXCLUDE_PATTERN"
    echo "\`\`\`"
    echo ""
    echo "# File Contents"
} > "$OUTPUT_FILE"

# 2. Find, filter, and append file contents
# Use the new combined rules to prune directories, then filter out binaries
find . \( "${COMBINED_FIND_ARGS[@]}" \) -prune -o -type f -not \( "${BINARY_EXCLUDE_ARGS[@]}" \) -print | while IFS= read -r file; do
    relativePath=$(echo "$file" | sed 's|^\./||')
    extension="${relativePath##*.}"
    if [[ "$relativePath" == "$extension" ]]; then extension="text"; fi
    
    # Append (>>) the content for each file to the existing file
    {
        echo "---"
        echo "File: $relativePath"
        echo "---"
        echo ""
        echo "\`\`\`$extension"
        # Use 'sed' to remove Windows carriage return ('\r') characters for LLM compatibility
        sed 's/\r$//' "$file"
        echo ""
        echo "\`\`\`"
        echo ""
    } >> "$OUTPUT_FILE"
done

echo "✅ Project successfully exported to '$OUTPUT_FILE' (patterns and binaries ignored)."
```
---
***
## SSH PERMISSION ON WINDOWS

**Please follow these steps carefully.**

1.  **Open PowerShell as Administrator:**
    *   Click the Start Menu.
    *   Type `PowerShell`.
    *   **Right-click** on "Windows PowerShell" and select **"Run as administrator"**. You must run it as an administrator to change ownership and permissions correctly.

2.  **Run the Following Commands One by One:**
    *   Copy each command block below, paste it into the PowerShell window, and press Enter. Wait for it to complete before moving to the next one.
    *   These commands will navigate to your user profile, take ownership of the `.ssh` folder, and then lock it down so only your user can access it.

    **Command 1: Go to your user profile directory**
    ```powershell
    cd C:\Users\your_user_name
    ```

    **Command 2: Take ownership of the `.ssh` folder and everything inside it.**
    ```powershell
    icacls .ssh /T /Q /C /setowner "your_user_name"
    ```

    **Command 3: Reset all permissions on the folder.**
    ```powershell
    icacls .ssh /T /Q /C /reset
    ```

    **Command 4: Grant your user (`your_user_name`) full control.** (This is the most important step).
    ```powershell
    icacls .ssh /T /Q /C /grant your_user_name:F
    ```

    **Command 5: Remove permissions for everyone else (inheritance).**
    ```powershell
    icacls .ssh /T /Q /C /inheritance:r
    ```

3.  **Verify the Permissions (Optional but Recommended):**
    *   Run this final command to see who has access to the `config` file.
    ```powershell
    icacls C:\Users\your_user_name\.ssh\config
    ```
    *   The output should show a line like `your_user_name:(F)` or `LAPTOP\your_user_name:(F)` and **no other users or groups** (like `Administrators` or `SYSTEM`). If you see other users, something went wrong, but these commands are usually very effective.

---
***

## LARGE FILE TRANSFER
**netcat**
Known as the "network swiss army knife," this method is faster than scp or rsync for large transfers on a trusted local network because it lacks encryption overhead. 
On the receiving machine:  
`nc -l -p 1234 > received_file`  
On the sending machine:  
`nc remote_ip 1234 < file_to_send`  


---
***

##   MANAGING MULTIPLE SSH IDENTITIES ON ONE SERVER

This guide explains how to set up and use a separate SSH identity (SSH Key) for specific GitHub repositories. This is useful when multiple people share a server or when you want to keep your personal projects separate from work or team projects.

---

### Part 1: Initial Setup (One-time)

These steps create your new identity and tell the server how to use it.

#### 1. Generate a New SSH Key
This command creates a unique "digital fingerprint" for your account.
```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_adarsh1927 -N "" -C "your_email@example.com"
```
*   `-t ed25519`: The type of key (modern and secure).
*   `-f ~/.ssh/id_adarsh1927`: The filename for your key.
*   `-N ""`: No passphrase (optional, for convenience).
*   `-C "email"`: A label to help you identify the key on GitHub.

#### 2. Configure the SSH Alias
We need to tell the server to use this specific key when connecting to GitHub for your projects. Edit (or create) the file `~/.ssh/config`:
```ssh
Host github-adarsh
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_adarsh1927
    IdentitiesOnly yes
```
*   **Host github-adarsh**: This is your "nickname" for the connection. You will use this instead of `github.com` in your Git URLs.
*   **IdentityFile**: Points directly to your new private key.
*   **IdentitiesOnly yes**: Ensures only this key is tried for this connection.

#### 3. Add the Public Key to GitHub
You must give GitHub the "public" half of your key so it can recognize you.
1. Run `cat ~/.ssh/id_adarsh1927.pub` and copy the output.
2. On GitHub: **Settings > SSH and GPG keys > New SSH key**.
3. Paste the key and save.

---

### Part 2: Working with Repositories

#### For a NEW Repository (Initialization)
When you start a new project folder and want it to use your identity:
```bash
# 1. Initialize the folder
git init

# 2. Add the remote using your ALIAS (github-adarsh)
git remote add origin git@github-adarsh:username/repository-name.git

# 3. Set your local git identity (so your name appears on commits)
git config user.name "Your Name"
git config user.email "your_email@example.com"
```

#### For an EXISTING Repository (Migration)
If a folder is already a Git repo but using the wrong identity:
```bash
# 1. Update the remote URL to use the alias
git remote set-url origin git@github-adarsh:username/repository-name.git

# 2. Update local identity if needed
git config user.name "Your Name"
git config user.email "your_email@example.com"
```

---

### Why we do this?
*   **Isolation**: Your `git pull` and `git push` commands won't interfere with others.
*   **Security**: You aren't sharing a single team key for your personal private projects.
*   **Convenience**: By using the alias in the URL (e.g., `git@github-adarsh:...`), the server automatically knows which key to grab from your `~/.ssh/config`.

---

### Verification Command
To test if your identity is working correctly:
```bash
ssh -T git@github-adarsh
```
You should see: *"Hi [YourUsername]! You've successfully authenticated..."*

---
***

## CONNECT TO A COMPUTER VIA SSH
1. On the new user's computer, create a key (skip this if they already have one):  
    `ssh-keygen -t ed25519`
2. Then copy it to the PC. On Linux or Mac:  
`ssh-copy-id newuser@192.168.0.11`

On Windows (PowerShell):  
type `$env:USERPROFILE\.ssh\id_ed25519.pub | ssh newuser@192.168.0.11 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"`
3. In terminal(linux) or gitbash in windows:  
`ssh USER@LOCAL_IP`
    

