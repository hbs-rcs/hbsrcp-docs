# Troubleshooting

## GPU Provisioning "Fails"

<img width="1510" height="576" alt="image" src="https://github.com/user-attachments/assets/b0e7c108-cb5f-4225-90aa-445fcd828009" />

GPU instances are occasionally unavailable due to limited capacity in AWS regions. If your session shows a **Failed** status, terminate it and try launching a new session with a similar configuration, or wait a few minutes and try again — availability often changes quickly. To add additional configurations to your launchers, please see our documentation [here](manageprojects.md#modify-services). 

## Globus Folders Appear as 0-Byte Files
Directories created via Globus may initially appear as 0-byte files. This happens because folders transferred through Globus are stored in Amazon S3 (your project space) with the content type `application/x-globus-dir-placeholder`, which S3 treats as a file rather than a directory. After transferring folders through Globus, open each folder once from the RCP Files tab so its content type is updated and recognized as a directory, or, if using an active utility session, restart the session.

## Troubleshooting “Request Entity Too Large” During a Globus Transfer

### Problem

You may see a **“Request Entity Too Large”** error when uploading a large file through the Globus web page.

### Recommended solution

Use **Globus Connect Personal** to make your computer a Globus endpoint, then transfer the files through Globus File Manager.

### Set up Globus Connect Personal

1. Install [Globus Connect Personal](https://www.globus.org/globus-connect-personal) on the computer that has your files.
2. Sign in using the same account you use for Globus.
3. Give your computer a recognizable name during setup, such as `JHarvard-Laptop`.
4. Make sure the folder containing your data is included in the folders Globus Connect Personal can access. By default, this is usually your home folder.

### Transfer the files

1. Open the Globus web app and go to **File Manager**.
2. Switch to the two-panel view.
3. In the **left panel**, search for your computer’s name and navigate to the folder containing your data.
4. In the **right panel**, search for the RCP collection and navigate to your project folder.
5. Select the file or folder on the left, then click **Start** to begin the transfer. You can also drag the selection from the left panel to the right panel.

Globus can transfer entire folders. If the connection drops, the transfer can resume rather than requiring you to start over. Globus will send an email when the transfer finishes.

### Keep in mind

- Keep your computer turned on and awake, and leave Globus Connect Personal running, until the transfer completes.
- A VPN connection may be required. If you cannot connect to the collection, try connecting to the VPN or contact [RCS](mailto:research@hbs.edu).

### If the transfer still does not work

Check that Globus Connect Personal is running, that the data folder is listed as accessible, and that you selected the correct RCP collection and project folder. If you still run into issues, contact [RCS](mailto:research@hbs.edu) for help.
