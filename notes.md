24-11 > linux and github setup done

24-11 > setup done

24-11 > curl result HTTP 200 OK - connection to localhost successful

24-11 > port means the gate or door the server connects to. port 8000 = python started small webserver
output 200 means successful ; 404 means file not found
if you get a connection refused message, nothing is listening on the port - server stopped/crashed or incorrect port; request did not reach the intended webserver.

25-11 >  daemon-reload- works like refresh; it does not restart any services; it only updates systemd’s understanding of the system’s configuration.
run systemctl daemon-reload after file modifications

reset-failed- to clear failure status or count so the service in question restarts clean; when a service has crashed or failed, and you’ve fixed the underlying issue
run systemctl reset-failed 

26-11 > started the service successfully, tried to (kill) the process - done
service status was inactive and did not restart automatically (basically shutdown command)
Nov 25 00:05:25 Ahsans-Notebook systemd[1]: webtest.service: Failed with result 'exit-code'.
Nov 25 00:05:25 Ahsans-Notebook systemd[1]: Failed to start webtest.service - Practice Python web server.


the scheduled restart in the code was effective when retrying the same steps and killing with (kill -9) command (basically end task so system sees it as fail, so the code executes as the condition is met for Exec)
Nov 25 00:39:06 Ahsans-Notebook systemd[1]: webtest.service: Main process exited, code=killed, status=9/KILL
Nov 25 00:39:06 Ahsans-Notebook systemd[1]: webtest.service: Failed with result 'signal'.
Nov 25 00:39:06 Ahsans-Notebook systemd[1]: webtest.service: Scheduled restart job, restart counter is at 1.
Nov 25 00:39:06 Ahsans-Notebook systemd[1]: Started webtest.service - Practice Python web server.


26-11 > tried breaking it on purpose by changing workingdir in code - received Active: failed (Result: exit-code)
Process: 10966 ExecStart=/usr/bin/python3 -m http.server 8000 --bind 127.0.0.1 (code=exited, status=200/CHDIR)
fixed and ran successfully afterward

