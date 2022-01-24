Initially, the Jenkins Live Debugger will be implemented as a Python console application. This ensures that it can be run from any OS, as long as Python is installed, and that the core features can be tested and quickly changed. Later on, they can be easily integrated into a GUI.

The application leverages low-level Jenkins commands that can be issued from the command line/terminal, as opposed from the browser, such as replay-job and declarative-linter, both taking a file. To issue these commands, authentication to Jenkins is necessary, meaning that a user has to be previously set up. No authentication is the anonymous user, who does not have the authority to run most of the commands from Jenkins CLI. Therefore, it would be useful to have a config file that stores important information, such as URL, username and password, to avoid having to type it every time.

Breakpoint instructions can be added to a file, as well as other potential modifications for testing purposes. The problem is that the file, that is created on the user's local computer, needs to be in the Jenkins's host in order to be provided as argument to the low-level commands. This can be achieved by SSH transfer to a specified directory on the host computer.

Running the commands at this point is now easy, but how will the user see the output on the host terminal? It has to be sent back to the client. To achieve this, an HTTP server could be set up to run on the host computer. It would consist of different views corresponding to different commands, such as replay-job, that run the commands on the host computer and reply with the output message. Therefore, the Jenkins CLI is abstracted away from the user, who now only needs to send http requests with the correct arguments.


A config file is needed for each client. 
The commands available to the user will be:

* `declarative-linter -f path_to_file` => begins SSH transfer of given file to the Jenkins server computer; once completed, sends request with the filename as argument. This leverages the command below. Output of command is sent back as reply

  `java -jar jenkins-cli.jar -s URL:PORT  -auth user:password declarative-linter < file`

* `run-pipeline -n build_number -s path_to_file` => begins SSH transfer of given file to the Jenkins server computer; once completed, sends request with the build number and filename as arguments (both can be optional); there is no output, the results can be viewed from the Jenkins URL on a browser. It leverages the Jenkins CLI command

	`java -jar jenkins-cli.jar -s URL:PORT  -authuser:password replay-pipeline job-name -n build_number < file`

Additional functionality:
* **breakpoint** as a keyword => developer can add the breakpoint keyword in the file to rerun the pipeline with (using the run-pipeline command above). A parser will automatically replace the keyword with the actual instruction to run the script that pauses the pipeline and opens a terminal that can be viewed remotely by the user, and interacted with.
