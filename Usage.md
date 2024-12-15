# Usage

To run Cleandir, simply use the following syntax:

cleandir <path to dir>
Where <path to dir> is the path to the directory whose contents you want to delete.

Note: By default, Cleandir will prompt for confirmation before deleting files unless the -f or --force flag is specified.

# Flags

Cleandir includes several flags that change its behavior. Below are the available options:

## -f or --force
This flag forces the deletion of files and directories without prompting for confirmation.

cleandir -f <path to dir>
Use this flag when you want to delete all files in the specified directory automatically, without being asked to confirm each deletion.

## -d or --destroy
This flag removes a directory, along with all of its contents (files and subdirectories).

cleandir -d <path to dir>
When this flag is used, Cleandir will destroy the directory specified and all files/subdirectories within it.

## -p or --path
Use this flag to specify the path to the directory before other flags.

cleandir -p <path to dir> -f
This flag is particularly useful when you need to specify the path before applying other options (like -f or --force).

## -h or --help
Displays the help message, listing all available flags and options.

cleandir -h
This is useful if you need to quickly reference the usage instructions or flags.

## --verbose
This flag outputs detailed information about the deletion process, such as which files are being deleted and which directories are being destroyed.

cleandir --verbose <path to dir>
When used, Cleandir will print each file and directory it deletes, making it easier to track the progress of the operation.