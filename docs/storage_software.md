# 📦 Project Spaces, Storage, and Available Software and Analysis Tools
## Project Spaces
Project owners can request new projects using this [form](https://secure.hbs.edu/accountManagement/secure/research-computing-platform/projectspace/new). To add additional team members to a project space, contact [research@hbs.edu](mailto:research@hbs.edu). Remember that you will not be able to request a project space or be added to an existing project until you have logged into the RCP at least once.

The landing page of the RCP displays tiles with all projects that you have access to:

<img width="335" height="221" alt="image" src="https://github.com/user-attachments/assets/2254541a-c40a-44ca-97ae-85fd344be337" /><br>

Clicking on a project will bring you to the project workbench.  The workbench displays active [sessions](launchers_sessions.md#starting-sessions) on the top half of the page and available [launchers](launchers_sessions.md), each corresponding to different [analysis tools](storage_software.md#available-software), on the bottom half of the page: 

<img width="932" height="416" alt="image" src="https://github.com/user-attachments/assets/7d0a3ef0-ec55-4bcc-bc5f-d5e5bf6a656e" />

## Storage
### S3 Bucket
Each project has shared [S3 storage](https://aws.amazon.com/s3/) available to all members of a project. This can be accessed by clicking on the "Files" tab to the right of the Workbench:<br>

<img width="932" height="164" alt="image" src="https://github.com/user-attachments/assets/a11274fe-e86a-4630-bc66-c5afa492f534" /><br>

Please see our documentation about [Transferring Files](syncfiles.md) to learn more using this feature. 

### Database
The RCP offers database capabilities through a back-end connection to [Amazon Aurora](https://aws.amazon.com/rds/aurora/). Connection parameters, including the username, password, and hostname can be obtained by clicking on the "Service Credentials" box that appears in the upper right hand side of the Workbench. Clicking on the box will reveal the connection parameters:

<img width="596" height="200" alt="image" src="https://github.com/user-attachments/assets/d414855f-4162-4aa7-9796-bc4719667df4" />

#### Connecting to an Existing Database
See below for sample code to connect to your database using Python. If you prefer to use R, please contact RCS for customized instructions.

##### Python

Using the [mysql](https://dev.mysql.com/doc/connector-python/en/connector-python-examples.html) python package:

```
import mysql.connector 
# Connect to the database 
conn = mysql.connector.connect( 
    user = 'username', 
    password = 'password'', 
    host = 'endpoint', 
    database = ''databasename')
```

#### DBeaver

DBeaver can be found on the [Utility Launcher](storage_software.md/#utility-launcher). After opening it, connect to an existing database by clicking on "Connect to a Database," select SQL, MySQL, and then Next.

<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/60ab33c0-9187-4570-97e9-776de38adb3b" />
<br></br>

Using the information in the [Service Credentials](storage_software.md/#database) found on the Workbench tab, paste the Endpoint into the Server Host box, and replace the Username and Password with your service credentials. Click on the + SSH, SSL, tab and select SSL.

<img width="323" height="287" alt="image" src="https://github.com/user-attachments/assets/22e0f2cf-6e33-498c-bc6a-d8e5541b3de9" />
<br></br>

Unclick verify server certificate and click Finish.

<img width="322" height="289" alt="image" src="https://github.com/user-attachments/assets/3582ec75-f429-472a-a30e-17700d94bd76" />


#### Creating a New Database

!!! info inline end "Database Naming Requirements"
    
    Your database name must start with a letter, and can only consist of letters, numbers, or underscores!
There are several ways to create a new database from a DataFrame, which may have been loaded from various file formats (such as CSV or Parquet). Below is sample Python code demonstrating one approach.

##### Python

Using the [sqlalchemy](https://www.sqlalchemy.org/) python package:


```
from sqlalchemy import create_engine, text

# Define your Aurora cluster credentials and database name
AURORA_ENDPOINT = "endpoint" #The endpoint from the Service Credentials 
DB_USER = "username"
DB_PASSWORD = "password"
NEW_DB_NAME = "NewDatabase" #Database name of your choosing. Please note that the database name must start with a letter, and can only consist of letters, numbers, or underscores

try:
    # Create a SQLAlchemy engine
    engine = create_engine(f'mysql+pymysql://{DB_USER}:{DB_PASSWORD}@{AURORA_ENDPOINT}')

    # Create the database
    with engine.connect() as connection:
        connection.execute(text(f"CREATE DATABASE IF NOT EXISTS {NEW_DB_NAME}"))

    # Add the DataFrame to the database
    df.to_sql(name='my_table', con=engine, schema=NEW_DB_NAME, if_exists='replace', index=False)

except Exception as e:
    print(f"An error occurred: {e}")
```

## Available software and analysis tools

The RCP launchers feature the most commonly used research software and analysis tools, including *Rstudio*, *Spyder*, *VSCode*, and *Stata*. Additionally, if applicable for the software, each launcher is preloaded with commonly used packages and modules. 

### Installing Packages or Modules

!!! important inline end
     **Please note that the packages and modules you install are only available within a launcher, and not across the project's launchers**. If you terminate the launcher, these packages and modules will be deleted. 

If the package that you need to use is **not** preloaded, you can install it using the usual commands.

#### Installing R Packages

Using the standard command for  `install.packages()` command from within RStudio will download and install the specified packages. 

``` sh
install.packages('somepkg')
```
#### Installing Python Modules

Python modules can be installed using the `pip install` command:

``` sh
pip install some_module
```

To update/upgrade a module already installed, include also the `--upgrade` option: 

``` sh
pip install --upgrade some_module
```

### Utility Launcher

The RCP features a Utility Launcher that makes it even easier to access commonly used desktop applications directly within your research environment. Use the Utility Launcher to quickly open tools such as:

* [LibreOffice](https://www.libreoffice.org/) for spreadsheets and documents
* File and database browsers like [DBeaver](https://dbeaver.io/)
* Data transfer tools like [FileZilla](https://filezilla-project.org/) and [rclone](https://rclone.org/)
* Additional desktop applications, without any local installation or setup

To see all available applications, first, click on the oval button in the upper left-hand side of the screen:<br></br>
<img width="140" height="59" alt="image" src="https://github.com/user-attachments/assets/699f36fa-9d72-4ed3-a19c-8ff59cf15627" />
<br></br>
Second, click on the app grid to reveal the installed applications:

<img width="607" height="323" alt="image" src="https://github.com/user-attachments/assets/3f672773-2164-4fd3-a147-36ef8b8b3418" />

## Running Background Jobs

A background job lets you start a computation and walk away; it keeps running on the server even after you close your browser, and the results are waiting for you when you come back. 

There are several ways to run background jobs on RCP, and selecting which to use depends on your use case. For small to medium jobs that can leverage the CPUs in a software's launcher for parallelization (if needed), you can run the background jobs in that launcher. For larger, more complex jobs that require a scheduler and/or extensive parallelization and resources, we recommend using the terminal provided in the [Parallel Computing Services (PCS)](storage_software.md#amazons-parallel-computing-services-pcs) launcher. 

### Research Software Launchers

Below, we provide detailed instructions and a video describing how to run long-running jobs in different launchers.

<details>
<summary>Jupyter</summary>

<h2>Overview</h2>

<p>This guide explains two ways to run long-running Python jobs in the background using JupyterLab on the HBS Research Computing Platform (RCP).</p>

<blockquote>
<p><strong>Important:</strong> JupyterLab behaves differently from RStudio and VSCode. When you reconnect to a notebook after closing the tab, the notebook cells will appear idle (showing <code>[ ]</code> instead of <code>[*]</code>). This is misleading — the kernel <strong>IS</strong> still running in the background. Always verify using the terminal command described in Step 3 of Method 1.</p>
</blockquote>

<iframe width="560" height="315" src="https://www.youtube.com/embed/AQ60-MvZtQk" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

<hr>

<h2>Methods at a Glance</h2>

<table>
<tr>
<th>Method 1: Run Notebook &amp; Close Tab</th>
<th>Method 2: Terminal with nohup</th>
</tr>
<tr>
<td>Run notebook cells, close the tab, and reconnect. The kernel continues running even though the notebook appears idle.<br><br>Verify progress via the terminal.</td>
<td>Open a Terminal from the Launcher and use <code>nohup</code> to run a Python script fully detached.<br><br><strong>Best for:</strong> jobs where you want live monitoring and full stop/start control.</td>
</tr>
</table>

<hr>

<h2>Method 1: Run in Notebook &amp; Close the Tab</h2>

<h3>Step 1 — Open a New Notebook</h3>

<p>In JupyterLab, click the <strong>+</strong> button or go to <strong>File &gt; New Launcher</strong>. Under the <strong>Notebook</strong> section, click <strong>Python 3 (ipykernel)</strong> to create a new notebook.</p>

<h3>Step 2 — Paste and Run the Script</h3>

<p>In the first cell, paste your code. This example is called <code>video_test.py</code>:</p>

<pre><code class="language-python">import time
from datetime import datetime

with open("notebook_test.log", "w") as f:
    for i in range(60):
        msg = f"{datetime.now():%H:%M:%S} - Step {i+1} - still running"
        print(msg)
        f.write(msg + "\n")
        f.flush()
        time.sleep(5)

print("Done!")
</code></pre>

<p>Click the <strong>Run</strong> button (or press <strong>Shift+Enter</strong>) to execute the cell. You will see timestamped output appearing in the cell output area. The script also writes progress to a log file in your home directory.</p>

<h3>Step 3 — Close the Browser Tab</h3>

<p>While the cell is still running (shown by <code>[*]</code> next to it), close the JupyterLab browser tab. The kernel will continue executing in the background.</p>

<h3>Step 4 — Reconnect and Verify</h3>

<p>Return to the HBS RCP and click <strong>Connect</strong> on your JupyterLab session. Open your notebook. You may notice that the cell now shows <code>[ ]</code> (empty brackets) instead of <code>[*]</code> — this indicates that the notebook's display has disconnected from the kernel output.</p>

<blockquote>
<p><strong>The notebook appearing idle does NOT mean the job has stopped.</strong> The kernel continues running on the server.</p>
</blockquote>

<p>To confirm the job is still running, open a new <strong>Terminal</strong> from the Launcher and run:</p>

<pre><code class="language-bash">tail -f /your/home/directory/your_file_name.log
</code></pre>

<p>You should see new timestamped lines appearing, proving the notebook is still executing. Press <strong>Ctrl+C</strong> to stop watching the log.</p>

<hr>

<h2>Method 2: Terminal with nohup</h2>

<h3>Step 1 — Open a Terminal from the Launcher</h3>

<p>In JupyterLab, open the Launcher (click the <strong>+</strong> button or <strong>File &gt; New Launcher</strong>). Scroll down to the <strong>Other</strong> section and click the <strong>Terminal</strong> tile. A bash shell will open in a new tab.</p>

<h3>Step 2 — Launch the Background Job</h3>

<p>In the terminal, run:</p>

<pre><code class="language-bash">nohup python your_file_name.py &gt; output.log 2&gt;&amp;1 &amp;
</code></pre>

<p><strong>What each part means:</strong></p>

<table>
<tr>
<th>Part</th>
<th>Description</th>
</tr>
<tr>
<td><code>nohup</code></td>
<td>Keeps the job running after logout</td>
</tr>
<tr>
<td><code>python your_file_name.py</code></td>
<td>Runs your Python script</td>
</tr>
<tr>
<td><code>&gt; output.log</code></td>
<td>Captures all printed output</td>
</tr>
<tr>
<td><code>2&gt;&amp;1</code></td>
<td>Also captures errors</td>
</tr>
<tr>
<td><code>&amp;</code></td>
<td>Runs the process in the background</td>
</tr>
</table>

<p>A process ID will appear (e.g., <code>[1] 18079</code>). Note this number. You can now close the browser tab — the job continues running.</p>

<h3>Step 3 — Monitor Job Progress</h3>

<pre><code class="language-bash">tail -f output.log
</code></pre>

<p>New lines appear in real time. Press <strong>Ctrl+C</strong> to stop watching without stopping the job.</p>

<h3>Step 4 — Check Whether the Job is Still Running</h3>

<pre><code class="language-bash">jobs
</code></pre>

<p>You will see:</p>

<pre><code>[1]+  Running    nohup python your_file_name.py &gt; output.log 2&gt;&amp;1 &amp;
</code></pre>

<hr>

<h2>Stopping a Background Job</h2>

<p>Run these commands in the JupyterLab terminal.</p>

<h3>Method A — Kill by Job Number</h3>

<pre><code class="language-bash">kill 18079
</code></pre>

<p>Replace <code>18079</code> with the job number shown when you launched the job.</p>

<h3>Method B — Kill by Process ID</h3>

<pre><code class="language-bash">kill %1
</code></pre>

<h3>Method C — Kill by Script Name</h3>

<pre><code class="language-bash">pkill -f video_test.py
</code></pre>

<hr>

<h2>Best Practices</h2>

<ul>
<li>Test on a small sample before launching a full run.</li>
<li>Use log files to monitor progress and catch errors.</li>
<li>Remember: a notebook showing <code>[ ]</code> does <strong>not</strong> mean the job has stopped — always verify with <code>tail -f</code>.</li>
<li>Confirm your script writes files to the expected paths before starting.</li>
</ul>

<hr>

<h2>Getting Help</h2>

<p>If you run into any issues with background jobs or anything else on the RCP, the HBS Research Computing team is here to help.</p>

<p>📧 <strong>Email:</strong> <a href="mailto:research@hbs.edu">research@hbs.edu</a></p>

</details>

<details>

<summary>RStudio</summary>

<h2>Overview</h2>

<p>This guide explains two ways to run long-running R jobs in the background using RStudio on the HBS Research Computing Platform (RCP).</p>

<iframe width="560" height="315" src="https://www.youtube.com/embed/BjQMP3xFh3w" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

<hr>

<h2>Methods at a Glance</h2>

<table>
<tr>
<th>Method 1: Close the Browser Tab</th>
<th>Method 2: Terminal with nohup</th>
</tr>
<tr>
<td>Run your script in the RStudio console, then close the tab. The session keeps running. When you reconnect, your output will be waiting.<br><br><strong>Best for:</strong> simple scripts you want to kick off quickly.</td>
<td>Use RStudio's built-in Terminal with the <code>nohup</code> command to launch a script that runs fully detached from the browser session.<br><br><strong>Best for:</strong> long jobs where you want monitoring and control.</td>
</tr>
</table>

<hr>

<h2>Method 1: Close the Browser Tab</h2>

<h3>Step 1 — Create and Save a Test Script</h3>

<p>Open RStudio and create a new R script. This example script named <code>video_test.R</code> simulates a long-running analysis by printing a status message every 5 seconds for 60 iterations (5 minutes total).</p>

<pre><code class="language-r">for (i in 1:60) {
  print(paste("Step", i, "- still running"))
  Sys.sleep(5)
}
print("Done!")
</code></pre>

<h3>Step 2 — Run the Script</h3>

<p>With your script open, click the <strong>Run</strong> button in RStudio (or press <strong>Ctrl+Enter</strong> / <strong>Cmd+Enter</strong>) to execute the code. You will see output appearing in the Console panel:</p>

<pre><code>[1] "Step 1 - still running"
[1] "Step 2 - still running"
...
</code></pre>

<h3>Step 3 — Close the Browser Tab</h3>

<p>Once the script is running, close the RStudio browser tab. The R session will continue running on the server in the background.</p>

<h3>Step 4 — Reconnect and View Results</h3>

<p>Navigate back to the HBS RCP and click <strong>Connect</strong> on your RStudio session. Scroll through the Console output to confirm the script continued running while the tab was closed.</p>

<hr>

<h2>Method 2: Terminal with nohup</h2>

<h3>Step 1 — Open the Terminal</h3>

<p>In RStudio, click the <strong>Terminal</strong> tab at the bottom of the screen (next to the Console tab). A bash shell connected to the server will open.</p>

<h3>Step 2 — Launch the Background Job</h3>

<p>In the Terminal, run the following command and press Enter:</p>

<pre><code class="language-bash">nohup Rscript your_file_name.R &gt; output.log 2&gt;&amp;1 &amp;
</code></pre>

<p><strong>What each part means:</strong></p>

<table>
<tr>
<th>Part</th>
<th>Description</th>
</tr>
<tr>
<td><code>nohup</code></td>
<td>Keeps the job running after you log out or close the browser</td>
</tr>
<tr>
<td><code>Rscript your_file_name.R</code></td>
<td>Runs your R script from the command line</td>
</tr>
<tr>
<td><code>&gt; output.log</code></td>
<td>Redirects all printed output to a log file</td>
</tr>
<tr>
<td><code>2&gt;&amp;1</code></td>
<td>Also captures error messages in the same log</td>
</tr>
<tr>
<td><code>&amp;</code></td>
<td>Sends the process to the background immediately</td>
</tr>
</table>

<p>After pressing Enter, a process ID (PID) and job number will appear, for example:</p>

<pre><code>[1] 17942
</code></pre>

<p>This number is your job identifier. Note it down in case you need to stop the job later. You can now close the browser tab — the job will keep running.</p>

<h3>Step 3 — Monitor Job Progress</h3>

<p>To see the live output of your running job, reopen RStudio, go to the Terminal, and type:</p>

<pre><code class="language-bash">tail -f output.log
</code></pre>

<p>New lines will appear in real time as Rscript runs. Press <strong>Ctrl+C</strong> to stop watching the log — this does <strong>NOT</strong> stop the job itself.</p>

<h3>Step 4 — Check Whether the Job is Still Running</h3>

<p>To verify the job is running in the background, type:</p>

<pre><code class="language-bash">jobs
</code></pre>

<p>You will see output like:</p>

<pre><code>[1]+  Running    nohup Rscript your_file_name.R &gt; output.log 2&gt;&amp;1 &amp;
</code></pre>

<hr>

<h2>Stopping a Background Job</h2>

<p>If you discover a bug or need to cancel the job, there are three methods. All are run in the Terminal.</p>

<h3>Method A — Kill by Job Number</h3>

<pre><code class="language-bash">kill 17942
</code></pre>

<p>Replace <code>17942</code> with the job number that was shown when you launched the job.</p>

<h3>Method B — Kill by Process ID</h3>

<pre><code class="language-bash">kill %1
</code></pre>

<h3>Method C — Kill by Script Name</h3>

<pre><code class="language-bash">pkill -f your_file_name.R
</code></pre>

<p>Useful if you have lost track of the job number or PID.</p>

<p>In all cases, confirm termination by running <code>jobs</code> again — you should see <code>Terminated</code> next to the job.</p>

<hr>

<h2>Best Practices</h2>

<ul>
<li>Test your script on a small sample before launching a full long-running job.</li>
<li>Validate that outputs look correct on a subset before scaling up.</li>
<li>Monitor <code>output.log</code> regularly with <code>tail -f</code> to catch errors early.</li>
<li>Confirm that your script writes output files to the expected paths before starting.</li>
<li>Save your script before running — unsaved edits will not be picked up.</li>
</ul>

<hr>

<h2>Getting Help</h2>

<p>If you run into any issues with background jobs or anything else on the RCP, the HBS Research Computing team is here to help.</p>

<p>📧 <strong>Email:</strong> <a href="mailto:research@hbs.edu">research@hbs.edu</a></p>

</details>

<details>

<summary>Stata</summary>

<h2>Overview</h2>

<p>This guide explains two ways to run long-running Stata do-files in the background on the HBS Research Computing Platform (RCP).</p>

<iframe width="560" height="315" src="https://www.youtube.com/embed/43Kzsl1O8QU" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

<hr>

<h2>Methods at a Glance</h2>

<table>
<tr>
<th>Method 1: Close the Browser Tab</th>
<th>Method 2: Terminal with nohup</th>
</tr>
<tr>
<td>Run your do-file from the Stata console, then close the browser tab. The session keeps running.<br><br><strong>Best for:</strong> quick kick-off with no extra commands.</td>
<td>Open a Terminal via the Stata desktop app grid and use <code>nohup stata -b do</code> to run the do-file fully detached.<br><br><strong>Best for:</strong> long jobs where you want monitoring and control.</td>
</tr>
</table>

<hr>

<h2>Method 1: Close the Browser Tab</h2>

<h3>Step 1 — Create and Save a Test Do-File</h3>

<p>Open Stata, create a new do-file, and paste your code inside. This example code called <code>video_test.do</code> displays a message every 5 seconds (5000 milliseconds) for 60 iterations.</p>

<pre><code class="language-stata">forvalues i = 1/60 {
    display "Step `i' - still running"
    sleep 5000
}
</code></pre>

<h3>Step 2 — Run the Do-File</h3>

<p>You will see output appearing in the Results window:</p>

<pre><code>Step 1 - still running
Step 2 - still running
...
</code></pre>

<h3>Step 3 — Close the Browser Tab</h3>

<p>While the do-file is still running, close the Stata browser tab. The Stata session will continue running on the server in the background.</p>

<h3>Step 4 — Reconnect and View Results</h3>

<p>Return to the HBS RCP and click <strong>Connect</strong> on your Stata session. The Results window will show output produced while the tab was closed.</p>

<hr>

<h2>Method 2: Terminal with nohup</h2>

<h3>Step 1 — Open Terminal</h3>

<p>Stata on RCP runs inside a Linux desktop environment. To open a terminal, follow these two steps:</p>

<ol>
<li>Click the <strong>oval/grid button</strong> in the top-left corner of the Stata desktop to open the application menu.</li>
<li>In the app grid, find and click the <strong>Terminal</strong> icon to open a bash shell window.</li>
</ol>

<h3>Step 2 — Launch the Background Job</h3>

<p>In the terminal, run the following command and press Enter:</p>

<pre><code class="language-bash">nohup stata -b do your_file_name.do &gt; output.log 2&gt;&amp;1 &amp;
</code></pre>

<p><strong>What each part means:</strong></p>

<table>
<tr>
<th>Part</th>
<th>Description</th>
</tr>
<tr>
<td><code>nohup</code></td>
<td>Keeps the job running after logout or browser close</td>
</tr>
<tr>
<td><code>stata -b do</code></td>
<td>Runs Stata in batch (non-interactive) mode, executing a do-file</td>
</tr>
<tr>
<td><code>your_file_name.do</code></td>
<td>The do-file to run</td>
</tr>
<tr>
<td><code>&gt; output.log</code></td>
<td>Redirects console output to a log file</td>
</tr>
<tr>
<td><code>2&gt;&amp;1</code></td>
<td>Also captures error messages</td>
</tr>
<tr>
<td><code>&amp;</code></td>
<td>Runs the process in the background</td>
</tr>
</table>

<p>A process ID and job number will appear (e.g., <code>[1] 21449</code>). Note this number. You can now close the browser tab — the job continues running.</p>

<blockquote>
<p><strong>Note:</strong> Stata batch mode also automatically creates a <code>.log</code> file matching your do-file name (e.g., <code>video_test.log</code>) in the current directory. This log captures the full Stata output including all displayed results.</p>
</blockquote>

<h3>Step 3 — Monitor Job Progress</h3>

<p>To watch the live output from your Stata job, reopen the terminal and run:</p>

<pre><code class="language-bash">tail -f your_file_name.log
</code></pre>

<p>New lines will appear in real time as Stata runs. Press <strong>Ctrl+C</strong> to stop watching the log — this does <strong>NOT</strong> stop the job itself.</p>

<h3>Step 4 — Check Whether the Job is Still Running</h3>

<pre><code class="language-bash">jobs
</code></pre>

<p>You will see output like:</p>

<pre><code>[1]+  Running    nohup stata -b do your_file_name.do &gt; output.log 2&gt;&amp;1 &amp;
</code></pre>

<hr>

<h2>Stopping a Background Job</h2>

<p>Run these commands in the terminal. If you noted the process ID and job number previously, you can use the first two methods.</p>

<h3>Method A — Kill by Job Number</h3>

<pre><code class="language-bash">kill 21449
</code></pre>

<p>Replace <code>21449</code> with the job number that was shown when you launched the job.</p>

<h3>Method B — Kill by Process ID</h3>

<pre><code class="language-bash">kill %1
</code></pre>

<h3>Method C — Kill by Do-File Name</h3>

<pre><code class="language-bash">pkill -f video_test.do
</code></pre>

<p>Useful if you have lost track of the job number or PID. Replace <code>video_test.do</code> with the name of your do-file.</p>

<p>In all cases, confirm termination by running <code>jobs</code> again — you should see <code>Terminated</code> next to the job.</p>

<hr>

<h2>Best Practices</h2>

<ul>
<li>Test your do-file on a small sample before launching a full long-running job.</li>
<li>Validate that outputs look correct on a subset before scaling up.</li>
<li>Monitor your log file with <code>tail -f</code> to catch errors early.</li>
<li>Confirm that your do-file writes datasets to the expected paths before starting.</li>
<li>Save your do-file before running — unsaved edits will not be picked up.</li>
</ul>

<hr>

<h2>Getting Help</h2>

<p>If you run into any issues with background jobs or anything else on the RCP, the HBS Research Computing team is here to help.</p>

<p>📧 <strong>Email:</strong> <a href="mailto:research@hbs.edu">research@hbs.edu</a></p>

</details>

<details>
<summary>VSCode</summary>

<h2>Overview</h2>

<p>This guide explains two ways to run long-running Python jobs in the background using VSCode on the HBS Research Computing Platform (RCP).</p>

<iframe width="560" height="315" src="https://www.youtube.com/embed/O1TMGFwOKpw" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

<hr>

<h2>Methods at a Glance</h2>

<table>
<tr>
<th>Method 1: Close the Browser Tab</th>
<th>Method 2: Terminal with nohup</th>
</tr>
<tr>
<td>Run your script using the VSCode play button, then close the tab. The session keeps running.<br><br><strong>Best for:</strong> quick kick-off with no extra commands.</td>
<td>Open a bash terminal in VSCode and use <code>nohup</code> to run the script fully detached.<br><br><strong>Best for:</strong> long jobs where you want monitoring and control.</td>
</tr>
</table>

<hr>

<h2>Method 1: Close the Browser Tab</h2>

<h3>Step 1 — Create and Save a Test Script</h3>

<p>Open VSCode and create a new file. This example code is called <code>video_testing.py</code>:</p>

<pre><code class="language-python">import time

for i in range(60):
    print(f"Step {i+1} - still running", flush=True)
    time.sleep(5)

print("Done!")
</code></pre>

<h3>Step 2 — Run the Script</h3>

<p>Click the <strong>play button</strong> (triangle) in the top-right corner of the editor. Output will appear in the Terminal panel at the bottom.</p>

<h3>Step 3 — Stop an Interactive Job (if needed)</h3>

<p>To stop a script that is currently running interactively, click the <strong>trash icon</strong> next to the Python terminal entry in the terminal panel.</p>

<h3>Step 4 — Close the Browser Tab</h3>

<p>Once the script is running, close the VSCode browser tab. The Python process continues on the server.</p>

<h3>Step 5 — Reconnect and View Results</h3>

<p>Return to the HBS RCP and click <strong>Connect</strong> on your VSCode session. The terminal will reconnect and show any output produced while you were away.</p>

<hr>

<h2>Method 2: Terminal with nohup</h2>

<h3>Step 1 — Open a Bash Terminal</h3>

<p>The <code>nohup</code> command must be run in a bash terminal — not the Python terminal used for interactive runs. Click the <strong>+</strong> dropdown in the Terminal panel and select <strong>bash</strong> to open a new bash shell.</p>

<h3>Step 2 — Launch the Background Job</h3>

<p>In the bash terminal, run:</p>

<pre><code class="language-bash">nohup python your_file_name.py &gt; output.log 2&gt;&amp;1 &amp;
</code></pre>

<p><strong>What each part means:</strong></p>

<table>
<tr>
<th>Part</th>
<th>Description</th>
</tr>
<tr>
<td><code>nohup</code></td>
<td>Keeps the job running after logout</td>
</tr>
<tr>
<td><code>python your_file_name.py</code></td>
<td>Runs your Python script</td>
</tr>
<tr>
<td><code>&gt; output.log</code></td>
<td>Redirects printed output to a log file</td>
</tr>
<tr>
<td><code>2&gt;&amp;1</code></td>
<td>Also captures errors in the same file</td>
</tr>
<tr>
<td><code>&amp;</code></td>
<td>Sends the process to the background</td>
</tr>
</table>

<p>A process number and job ID will appear (e.g., <code>[1] 41386</code>). Note this number. You can now close the browser — the job will continue running.</p>

<h3>Step 3 — Monitor Job Progress</h3>

<pre><code class="language-bash">tail -f output.log
</code></pre>

<p>New lines appear in real time. Press <strong>Ctrl+C</strong> to stop watching without stopping the job.</p>

<h3>Step 4 — Check Whether the Job is Still Running</h3>

<pre><code class="language-bash">jobs
</code></pre>

<p>You will see output like:</p>

<pre><code>[1]+  Running    nohup python your_file_name.py &gt; output.log 2&gt;&amp;1 &amp;
</code></pre>

<hr>

<h2>Stopping a Background Job</h2>

<p>Run these commands in the bash terminal.</p>

<h3>Method A — Kill by Job Number</h3>

<pre><code class="language-bash">kill 41386
</code></pre>

<p>Replace <code>41386</code> with the PID shown when you launched the job.</p>

<h3>Method B — Kill by Process ID</h3>

<pre><code class="language-bash">kill %1
</code></pre>

<h3>Method C — Kill by Script Name</h3>

<pre><code class="language-bash">pkill -f your_file_name.py
</code></pre>

<p>Useful when you have lost track of the process ID or job number.</p>

<hr>

<h2>Best Practices</h2>

<ul>
<li>Test on a small sample before launching a full run.</li>
<li>Validate output on a subset before scaling up.</li>
<li>Monitor <code>output.log</code> regularly with <code>tail -f</code>.</li>
<li>Confirm your script writes files to the expected paths before starting.</li>
</ul>

<hr>

<h2>Getting Help</h2>

<p>If you run into any issues with background jobs or anything else on the RCP, the HBS Research Computing team is here to help.</p>

<p>📧 <strong>Email:</strong> <a href="mailto:research@hbs.edu">research@hbs.edu</a></p>

</details>

---

### AWS Parallel Computing Service (PCS)

> ⚠️ **Important:** To use PCS, please ensure that the project owner has [enabled the Private Networking and EFS services, and the PCS launcher](manageprojects.md/#configure-services). The first time you launch PCS, it will take about 15 minutes to provision.

AWS [Parallel Computing Service (PCS)](https://docs.aws.amazon.com/pcs/latest/userguide/what-is-service.html) is a fully managed service that gives you access to a large compute cluster in the cloud. PCS allows you to submit computational jobs via submission scripts that can run across hundreds or thousands of CPUs simultaneously, dramatically reducing the time needed for large or complex analyses. You only pay for the computing time you use; AWS manages the underlying infrastructure.

**Note:** PCS uses [SLURM](https://slurm.schedmd.com/quickstart.html) submission scripts, whereas the HBSGrid uses an LSF scheduler. If you are moving from the HBSGrid to PCS, your batch submission scripts will need to be updated accordingly.

#### Accessing the PCS Launcher

Activate a PCS session and connect to it. Once the browser is connected, click on the oval in the upper left hand corner, select the app grid at the bottom of the screen, then open the Terminal:

<img width="576" height="448" alt="image" src="https://github.com/user-attachments/assets/28ba27f2-c4cd-4be1-ac63-baced5397b3f" />

#### Understanding PCS Storage Options

**To take full advantage of the high-performance storage in the PCS launcher (EFS and Lustre), please copy or move relevant files (code/data) from your project space's S3 bucket to the PCS storage system** (see instructions below). While you can technically work from files in your S3 bucket, you will not take advantage of the full power of the PCS system, and unexpected errors and job failures may occur as you cannot write streaming error or output files to the S3 bucket.

_Note: the EFS and Lustre volumes are visible to all users in your project and persist across PCS sessions until you Terminate the launcher._

**EFS: Recommended for single‑node, single‑stream work**

For single-node, single-stream work, we recommend using the EFS volume. When you log into PCS and open a Terminal, your default working directory is on EFS. If you would like to create a new folder within it, you can use the `mkdir <yourfolder>` command.

```
cd /home/ec2-user/<yourfolder>
```
**Lustre: Recommended for parallel, multi‑node work**

For high‑throughput, multi‑node workloads, use the Lustre volume mounted at `/shared`. If you would like to create a new folder within it, you can use the `mkdir <yourfolder>` command.

```
cd /shared/<yourfolder>
```

**Project Space (studies)**

To facilitate copying or moving files from your project space's S3 bucket to EFS or Lustre, the `studies` folder (i.e., your project space folder) is visible from the PCS launcher here:

```
cd /mnt/studies/<yourprojectspacename>
```
#### Copying Files from S3 to PCS Storage
Below is sample code to copy a folder containing your relevant code/files from your project's S3 storage to the PCS storage system using the Terminal.

Note that using the `-r` flag ensures that all files inside the folder, including subfolders, are copied.

**Copy to the EFS volume**
```
cp -r /mnt/studies/<yourprojectspacename>/<folderwithfiles> /home/ec2-user/<yourfolder> 
```

**Copy to the Lustre volume**

```
cp -r /mnt/studies/<yourprojectspacename>/<folderwithfiles> /shared/<yourfolder>
```
#### Running a Single-Node Job
<details>
<summary>Click to expand</summary>

<p><strong>1. Open the Terminal and navigate to your working folder</strong></p>

<p>For single-node jobs, we recommend using the EFS volume under <code>/home/ec2-user</code>:</p>

<pre><code>cd /home/ec2-user/&lt;yourfolder&gt;</code></pre>

<p><strong>2. Create a SLURM Job Script</strong></p>

<p>The example below is a simple SLURM job script that runs on a single node and writes output and error files to the folder you are working from. Save the script below as <code>job.sh</code> in your working directory.</p>

<pre><code>#!/bin/bash
#SBATCH -J single
#SBATCH -o single.%j.out
#SBATCH -e single.%j.err

echo "This is job ${SLURM_JOB_NAME} [${SLURM_JOB_ID}] running on ${SLURMD_NODENAME}, submitted from ${SLURM_SUBMIT_HOST}" &amp;&amp; sleep 60 &amp;&amp; echo "Job complete"
</code></pre>

<p>Below is a quick overview of the components of the bash script above; please see the <a href="https://slurm.schedmd.com/documentation.html">SLURM</a> documentation for additional detail.</p>

<table>
  <thead>
    <tr>
      <th>Component</th>
      <th>What It Is</th>
      <th>What It Does</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>#!/bin/bash</code></td>
      <td>Shebang line</td>
      <td>Tells the system to run this script using the Bash shell — must always be the first line</td>
    </tr>
    <tr>
      <td><code>#SBATCH -J single</code></td>
      <td>SLURM directive</td>
      <td>Sets the <strong>job name</strong> to <code>single</code> — this is what your job will be called in the queue</td>
    </tr>
    <tr>
      <td><code>#SBATCH -o</code> / <code>-e</code></td>
      <td>SLURM directive</td>
      <td>Sets the <strong>output</strong> (<code>-o</code>) and <strong>error</strong> (<code>-e</code>) log files — <code>%j</code> is replaced with the job ID at runtime (e.g. <code>single.12345.out</code> / <code>single.12345.err</code>)</td>
    </tr>
    <tr>
      <td><code>echo ... &amp;&amp; sleep 60 &amp;&amp; echo "Job complete"</code></td>
      <td>Job body</td>
      <td>Prints job details on start, waits <strong>60 seconds</strong> to simulate work, then prints a completion message — <code>&amp;&amp;</code> ensures each command only runs if the previous one succeeded</td>
    </tr>
    <tr>
      <td><code>${SLURM_JOB_NAME}</code> <code>${SLURM_JOB_ID}</code> <code>${SLURMD_NODENAME}</code> <code>${SLURM_SUBMIT_HOST}</code></td>
      <td>SLURM variables</td>
      <td>Automatically populated by SLURM at runtime — prints the job <strong>name</strong>, <strong>ID</strong>, <strong>compute node</strong>, and <strong>submit host</strong> inside the echo message</td>
    </tr>
  </tbody>
</table>

<p><strong>3. Determine the SLURM partition</strong></p>

<p>In the Terminal, run this command to store the name of the partition you are working on. This command queries SLURM for the on-demand partition name and stores it in <code>$PARTITION</code>, which is used in the next step. The partition name can change between sessions, so this approach is preferred over hard-coding it in your script.</p>

<pre><code>PARTITION=$(sinfo -h -o "%P" | grep ondemand | tr -d '*')</code></pre>

<p><strong>4. Submit the Job to SLURM</strong></p>

<p>Submit the job script to the SLURM scheduler. SLURM will return a job ID.</p>

<pre><code>sbatch --partition=$PARTITION job.sh</code></pre>

<p><strong>5. Monitor Job Status</strong></p>

<p>Use the job ID returned by <code>sbatch</code> to monitor the job using the <code>squeue</code> command.</p>

<pre><code>squeue --job &lt;job-id&gt;</code></pre>

<p>Example:</p>

<pre><code>squeue --job 1</code></pre>

<img width="773" height="60" alt="image" src="https://github.com/user-attachments/assets/3f67ac38-f1a8-4efa-a1e6-5092925e65a2" />

<br>

<p>Continue checking until the job reaches the R (running) state.</p>

<img width="767" height="46" alt="image" src="https://github.com/user-attachments/assets/dc3512eb-1e2d-424b-b284-eb71509e1d8f" />

<br>

<p>The job is complete when <code>squeue</code> no longer returns any output for the job ID.</p>

<img width="769" height="44" alt="image" src="https://github.com/user-attachments/assets/675d3ee1-84ee-4a6c-9cff-757e650e3b41" />

<p><strong>6. Review Job Output Files</strong></p>

<p>Once the job completes, inspect the contents of your folder to view the generated output and error files:</p>

<pre><code>ls</code></pre>

<img width="323" height="41" alt="image" src="https://github.com/user-attachments/assets/ca85b054-9c49-428c-b03f-c018b4c3a984" />

<br>

<p>View the contents of your output file:</p>

<pre><code>cat single.&lt;job-id&gt;.out</code></pre>

<p>It should read something similar to:</p>

<pre><code>This is job single [1] running on awsPcs-7bce-od-1, submitted from ip-10-0-5-102.ec2.internal
Job complete</code></pre>

</details>

#### Running a Multi-Node Job

⚠️ **Important**

Because the Lustre volume is costly, FSx for Lustre scratch storage is disabled by default. To run a multi-node job, select **Enable FSx for Lustre scratch storage** when starting a new PCS launcher. If you are transitioning batch scripts from the HBSGrid to RCP, please note that the multi-node job is **not** equivalent to job arrays on the cluster.

<details>
<summary>Click to expand</summary>

<p><strong>Note: This example uses the mpi4py package in Python, but you can run a similar multi-node job using other MPI wrappers (for example, MPI packages in R).</strong></p>

<p><strong>1. Open the Terminal and navigate to your working folder</strong></p>

<p>For multi-node jobs, we recommend using the Lustre volume mounted on <code>/shared</code>:</p>

<pre><code>cd /shared/&lt;yourfolder&gt;</code></pre>

<p><strong>2. Install the mpi4py package</strong></p>

<p>In the Terminal:</p>

<pre><code>pip install mpi4py</code></pre>

<p><strong>3. Create a Python MPI Script</strong></p>

<p>Save the script below as <code>hello_mpi.py</code> in your working directory.</p>

<pre><code>from mpi4py import MPI
import socket

comm = MPI.COMM_WORLD
rank = comm.Get_rank()
size = comm.Get_size()
hostname = socket.gethostname()

print(f"Hello from rank {rank} of {size} on {hostname}", flush=True)

all_hostnames = comm.gather(hostname, root=0)
if rank == 0:
    unique_nodes = set(all_hostnames)
    assert len(unique_nodes) &gt; 1, f"FAILED — all ranks landed on the same node: {unique_nodes}"
    print(f"PASSED — job ran across {len(unique_nodes)} nodes: {unique_nodes}")
</code></pre>

<p><strong>4. Create a SLURM Job Script</strong></p>

<p>The example below requests two nodes and runs two MPI tasks per node (4 total tasks). It writes output and error logs to your current working directory. Save the script below as <code>job.sh</code>.</p>

<p><strong>Note: Please ensure that you have included the IFACE code below. This detects the active network interface at runtime and directs MPI to use it for inter-node communication. Without it, MPI will not be able to communicate between nodes.</strong></p>

<pre><code>#!/bin/bash
#SBATCH -J multi
#SBATCH -o multi.%j.out
#SBATCH -e multi.%j.err
#SBATCH -N 2
#SBATCH --ntasks-per-node=2

IFACE=$(ip link show | awk '/state UP/ &amp;&amp; !/LOOPBACK/{print $2}' | tr -d ':')
mpirun --mca btl_tcp_if_include $IFACE python3 hello_mpi.py
</code></pre>

<p>Below is a quick overview of the components of the bash script above; please see the <a href="https://slurm.schedmd.com/documentation.html">SLURM</a> documentation for additional detail.</p>

<table>
  <thead>
    <tr>
      <th>Component</th>
      <th>What It Is</th>
      <th>What It Does</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>#!/bin/bash</code></td>
      <td>Shebang line</td>
      <td>Tells the system to run this script using the Bash shell — must always be the first line</td>
    </tr>
    <tr>
      <td><code>#SBATCH -J multi</code></td>
      <td>SLURM directive</td>
      <td>Sets the job name to <code>multi</code></td>
    </tr>
    <tr>
      <td><code>#SBATCH -o</code> / <code>-e</code></td>
      <td>SLURM directive</td>
      <td>Sets the output (<code>-o</code>) and error (<code>-e</code>) log files — <code>%j</code> is replaced with the job ID at runtime (e.g. <code>multi.12345.out</code> / <code>multi.12345.err</code>)</td>
    </tr>
    <tr>
      <td><code>#SBATCH -N 2</code></td>
      <td>SLURM directive</td>
      <td>Requests 2 compute nodes</td>
    </tr>
    <tr>
      <td><code>#SBATCH --ntasks-per-node=2</code></td>
      <td>SLURM directive</td>
      <td>Launches 2 MPI tasks on each node — 4 tasks total across the 2 nodes</td>
    </tr>
    <tr>
      <td><code>IFACE=$(ip link show | awk '/state UP/ &amp;&amp; !/LOOPBACK/{print $2}' | tr -d ':')</code></td>
      <td>Shell variable</td>
      <td>Queries the active non-loopback network interface at runtime and stores it in <code>$IFACE</code> — preferred over hardcoding in case the interface name varies</td>
    </tr>
    <tr>
      <td><code>mpirun --mca btl_tcp_if_include $IFACE python3 hello_mpi.py</code></td>
      <td>Job body</td>
      <td>Starts the MPI job restricted to the detected network interface and runs the Python script across all allocated tasks and nodes</td>
    </tr>
  </tbody>
</table>

<p><strong>5. Determine the SLURM partition</strong></p>

<p>In the Terminal, run this command to store the name of the partition you are working on. This command queries SLURM for the on-demand partition name and stores it in <code>$PARTITION</code>, which is used in the next step. The partition name can change between sessions, so this approach is preferred over hard-coding it in your script.</p>

<pre><code>PARTITION=$(sinfo -h -o "%P" | grep ondemand | tr -d '*')</code></pre>

<p><strong>6. Submit the Job to SLURM</strong></p>

<p>Submit the job script to the SLURM scheduler. SLURM will return a job ID.</p>

<pre><code>sbatch --partition=$PARTITION job.sh</code></pre>

<p><strong>7. Monitor Job Status</strong></p>

<p>Use the job ID returned by <code>sbatch</code> to monitor the job using the <code>squeue</code> command.</p>

<pre><code>squeue --job &lt;job-id&gt;</code></pre>

<p>Example:</p>

<pre><code>squeue --job 1</code></pre>

<img width="931" height="66" alt="image" src="https://github.com/user-attachments/assets/ed43de81-5259-4af5-8e62-c9ae9ad66916" />

<br>

<p>Continue checking until the job reaches the R (running) state. The job is complete when <code>squeue</code> no longer returns any output for the job ID.</p>

<img width="905" height="49" alt="image" src="https://github.com/user-attachments/assets/7bb8c729-0daa-43d2-a04c-c73d0d02d3a4" />

<p><strong>8. Review Job Output Files</strong></p>

<p>Once the job completes, inspect the contents of your folder to view the generated output and error files:</p>

<pre><code>ls</code></pre>

<img width="495" height="51" alt="image" src="https://github.com/user-attachments/assets/2e1e79b5-b8c0-4ec9-9545-0429fa60b167" />

<p>View the contents of your output file:</p>

<pre><code>cat multi.&lt;job-id&gt;.out</code></pre>

<p>It should read something similar to:</p>

<p><strong>Note: Because all 4 processes run in parallel, the order of the rank lines may vary between runs — this is normal. The PASSED line will always appear last.</strong></p>

<pre><code>Hello from rank 2 of 4 on ip-10-0-19-72.ec2.internal
Hello from rank 3 of 4 on ip-10-0-19-72.ec2.internal
Hello from rank 0 of 4 on ip-10-0-20-146.ec2.internal
Hello from rank 1 of 4 on ip-10-0-20-146.ec2.internal
PASSED — job ran across 2 nodes: {'ip-10-0-19-72.ec2.internal', 'ip-10-0-20-146.ec2.internal'}
</code></pre>

</details>



   
   
