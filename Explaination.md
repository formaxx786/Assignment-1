# Task 1

```commands

mkdir test_dir
touch test_dir/example.txt
mv test_dir/example.txt test_dir/renamed_example.txt

```
# Explanation:  
## mkdir (make directory) is used to create a new folder named test_dir.
## touch creates a new, empty file named example.txt inside the specified directory without opening a text editor.
## mv (move) is used to rename the file by changing its path/name from example.txt to renamed_example.txt.

# Task 2

```commands

cat /etc/passwd
head -n 5 /etc/passwd
tail -n 5 /etc/passwd

```
# Explanation: 
## cat reads the specified file (/etc/passwd) and outputs its entire contents to the terminal screen at once.
## head reads the beginning of a file. The -n 5 flag specifically restricts the output to only the first 5 lines.
## tail reads the end of a file. The -n 5 flag restricts the output to only the last 5 lines.

# Task 3

```commands

grep "root" /etc/passwd

```
# Explanation: 
## grep is a powerful search utility that scans the contents of /etc/passwd. It filters the file and prints only the specific lines that contain the exact string "root".

# Task 4

```commands

zip -r test_dir.zip test_dir
unzip test_dir.zip -d ../Task_4/unzipped_dir

```
# Explanation: 
## zip compresses files into an archive. The -r (recursive) flag ensures that the entire test_dir folder and all files inside it are included in the test_dir.zip archive.
## unzip extracts the compressed archive. The -d (destination) flag tells the system to place the extracted contents into a newly created folder named unzipped_dir.

# Task 5

```commands

wget  https://en.wikipedia.org/wiki/Text_file

```
# Explanation: 
## wget is a network utility command used to non-interactively download files from the internet over HTTP/HTTPS and save them directly into the current working directory in the terminal.

# Task 6

```commands

touch secure.txt
chmod a=r secure.txt

```
# Explanation: 
## chmod (change mode) modifies the read, write, and execute permissions of a file. a=r (all=read) assigns "read-only" permissions to the file owner, the user group, and all other users, ensuring the file cannot be modified or executed.

# Task 7

```commands

export MY_VAR="Hello, Linux!"
echo $MY_VAR

```
# Explanation: 
## export creates a new environment variable (MY_VAR) and assigns it a string value. It ensures this variable is available to the current terminal session and any child processes.
## echo prints the value stored inside the variable to the terminal screen to verify it was set correctly.