# KW Folder Organizer

## Purpose

Organize files in a directory into category folders based on file type (extension). Processes only top-level files in the target directory (non-recursive), moves them into predefined category folders (Images, Videos, Audio, Documents, Archives, Code, Other), and handles filename collisions by appending numeric suffixes.

## Requirements

- Python 3.10+
- Windows or Linux
- No external dependencies

## Quick Start

```bash
python kw_folder_organizer.py C:\Downloads --dry-run
```

## Usage

```bash
python kw_folder_organizer.py <path> [options]
```

### Options

- `path` - Path to the directory to organize (required, positional)
- `--dry-run` - Show what would happen without actually moving files
- `--verbose` - Print detailed operations for each file moved
- `--version` - Show tool version and exit

## Output

The tool creates category folders inside the target directory as needed and moves files into them. It prints a summary showing:

- Number of files moved (or would be moved in dry-run mode)
- Number of categories created

With `--verbose`, it prints each file move operation. With `--dry-run`, it prefixes each operation with `[DRY-RUN]` and shows what would happen without making changes.

## Safety Notes

- **Non-recursive**: Only processes files at the top level of the target directory; subdirectories and their contents are ignored
- **Always use `--dry-run` first**: Preview changes before committing to file moves
- **Collision handling**: If a file with the same name exists in the target category folder, the tool appends `_1`, `_2`, etc. to avoid overwriting
- **No undo**: File moves are permanent; organize carefully or use dry-run mode first
- **Permission errors**: If folder creation or file moves fail due to permissions, errors are printed to stderr and the tool continues with remaining files

## File Categories

- **Images**: .jpg, .jpeg, .png, .gif, .bmp, .webp
- **Videos**: .mp4, .mkv, .avi, .mov, .wmv
- **Audio**: .mp3, .wav, .flac, .aac, .ogg
- **Documents**: .pdf, .doc, .docx, .txt, .md, .rtf
- **Archives**: .zip, .rar, .7z, .tar, .gz
- **Code**: .py, .js, .ts, .cs, .java, .cpp, .h, .json, .php, .html, .css, .ps1, .sh
- **Other**: Any file types not listed above

## Examples

### Preview organization without making changes

```bash
python kw_folder_organizer.py C:\Downloads --dry-run
```

### Organize files in a directory

```bash
python kw_folder_organizer.py C:\Downloads
```

### Organize with detailed output

```bash
python kw_folder_organizer.py C:\Downloads --verbose
```

### Organize current directory

```bash
python kw_folder_organizer.py .
```

### Preview organization of a messy desktop

```bash
python kw_folder_organizer.py C:\Users\YourName\Desktop --dry-run
```

### Organize a project folder with verbose feedback

```bash
python kw_folder_organizer.py C:\Projects\UnsortedFiles --verbose
```
