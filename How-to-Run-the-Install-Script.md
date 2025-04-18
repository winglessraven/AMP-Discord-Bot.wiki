## Instructions for Running the AMP Discord Bot Install Script

### Getting Python 3

**For Windows:**
1. Go to the [Python website](https://www.python.org/downloads/windows/).
2. Download the latest Python 3 installer.
3. Run the installer and ensure you check the box "Add Python to PATH".
4. Follow the installation instructions.

**For Linux:**
1. Open a terminal.
2. Update your package list:
   ```sh
   sudo apt update
   ```
3. Install Python 3:
   ```sh
   sudo apt install python3
   ```

### Downloading and Running the Script

1. **Switch to the AMP user**:
   - Ensure you are running the script as the AMP user:
     ```sh
     sudo su -l amp
     ```

2. **Download the script**:
   - Download the `install_script.py` file using `wget`:
     ```sh
     wget https://raw.githubusercontent.com/winglessraven/AMP-Discord-Bot/master/install_script.py
     ```

3. **Run the Script**:
   - Navigate to the directory containing the script.
   - To install with interactive prompts:
     ```sh
     python3 install_script.py
     ```
   - To update existing instances only:
     ```sh
     python3 install_script.py --update-only
     ```
   - To run the script non-interactively using command-line switches:
     ```sh
     python3 install_script.py --base-path "/your/amp/instances/path" --ads-name "ADS01" --license-key "YOUR-LICENSE-KEY"
     ```
   - You can combine `--update-only` with other switches to skip prompts entirely:
     ```sh
     python3 install_script.py --update-only --base-path "/your/amp/instances/path" --ads-name "ADS01"
     ```

### Available Command-Line Switches

| Switch           | Description                                                  |
|------------------|--------------------------------------------------------------|
| `--base-path`    | Optional. Sets the base path to AMP instances                |
| `--ads-name`     | Optional. Sets the name of the ADS instance                  |
| `--license-key`  | Optional. Developer license key used for instance activation |
| `--update-only`  | Optional. Only update existing instances, skip activation    |

> If a switch is not provided, the script will prompt for input during execution.