# High-level system design overview

## User submission workflow
This section describes the flow from user submission of an assignment to the assessment is returned by the user.

Assignments are submitted over the HTTP protocol in the form of either stand-alone code-files or compressed archives containing entire projects. Possible future extensions include adding support for git where assignment submission only requires a simple 'git push' to a certain remote repository and assignment feedback is returned as a the commit-log message. A prerequisite of git support is the ability to uniquely identify users.

The current project, however, focuses primarily anonymous submission and assessment using HTTP.

We can provide different methods for using the submission interface by taking advantage of the various HTTP-request methods. For instance, we can distribute a custom client which will submit code in the current directory for assessment. The code, in this case, can be uploaded using the HTTP PUT method. The GET method can return a web-interface, allowing assessment of an assignment by uploading it using a HTML form. The assessment can then be shown on the web page. The latter should be made available for providing universal access to the assessment interface (from e.g. public terminals) and as a courtesy to users who aren't yet familiar with the command line.

A submission is identified by the URL it was submitted to. The submission URL contains the name of the course, assignment and optionally the user submitting the assignment. An example of a submission URL could be

`http://onlineta.org/osm-2015/week3/bad455`.

Alternatively, t