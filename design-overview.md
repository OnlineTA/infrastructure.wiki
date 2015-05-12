# High-level system design overview

## User submission workflow
This section describes the flow from user
submission of an assignment to the assessment is returned by the user.

Assignments are submitted over the HTTP protocol in the form of either
stand-alone code-files or compressed archives containing entire
projects. Possible future extensions include adding support for git
where assignment submission only requires a simple 'git push' to a
certain remote repository and assignment feedback is returned as a
part of the commit message. A prerequisite of git support is the
ability to uniquely identify users.

The current project, however, focuses primarily anonymous submission
and assessment using HTTP.

We can provide different methods for using the submission interface by
taking advantage of the various HTTP-request methods. For instance, we
can distribute a custom client which will submit code in the current
directory for assessment. The code, in this case, can be uploaded
using the HTTP PUT method. The GET method can return a web-interface,
allowing assessment of an assignment by uploading it using a HTML
form. The assessment can then be shown on the web page. The latter
should be made available for providing universal access to the
assessment interface (from e.g. public terminals) and as a courtesy to
users who aren't yet familiar with the command line.

A submission is identified by the URL it was submitted to. The
submission URL contains the name of the course, assignment and
optionally the user submitting the assignment. An example of a
submission URL could be

`http://onlineta.org/osm-2015/week3/bad455`
for an user-identifiable submission and
`http://onlineta.org/osm-2015/week3`
for an anonymous submission.

Alternatively, the required information could be provided as subdomains e.g.:
`http://week3.osm-2015.onlineta.org/`.

The naming scheme for courses, assignments and users can be decided on
at a very late stage of system acceptance testing. Even post final
deployment.

Using sub-domains possibly has superior support for load-balancing
between different servers since we can control which server receives a
submission depending on which IP-address we let a subdomain resolve
to. By using a very short TTL for a subdomain, we should be able to
move courses, assignments and/or groups of users between servers
relatively quickly. This method, however, requires significant testing
to make sure that we can reliably depend on the low TTL value being
honored by all intermediate caching DNS-servers. Cloudfront utilizes
relatively short TTL values (5 minutes) to do load balancing,
Microsoft AD also depends on being able to control which servers
clients connect to by changing DNS-entries with short TTL's. However,
in an AD-deployment it's usually safe to assume that all (if any)
caching DNS-servers between the server and client are under the
control of the organization responsible for running the AD-deployment.

When using HTTP for submission, an alternate (and probably preferable)
way of redirecting submissions between servers is by returning the
HTTP 302 status code when we want to redirect a submission to a
different server.

It should be noted that implementing support for distributing/scaling
assignment assessment across multiple servers is not a primary
objective of this project. Rather, we want to make sure that our
design and public interfaces supports transparent (where possible) addition of such
capabilities in the future.

## Returning assessment to the student
An important part of the assignment handling process is returning the
assessment of an assignment to the student. This section will discuss
possible approaches to solving this problem.

When we previously in this document mentioned this aspect of the
submission process, we discussed an approach that could be referred to
as "inline" submission assessment. In this approach, the submission
interface (website or command-line client) will block while an
assignment is being assessed and then, immediately after assessment
completion, the assessment is shown to the student. Assignment
processing delay(/latency) is a highly sensitive issue in this
approach.

Another possible approach is to assign a unique "queue-id" to each
incoming assignment and return this queue-id to the student. This
id-number can be used by the student to retrieve the assessment of
their assignment when it's available. This approach has the advantage
of not blocking the students interface while their assignment is being
assessed and allowing their historical assessments to remain
retrievable. Assessment delays are (within reason) also less of an
issue when using this approach.

A hybrid of the aforementioned approaches would still provide the
queue-id to the user but would, when allowed by the assessment delays,
also provide the assessment inline to the student.

The great concerns of allowing persistent storage of assessments are
a) how to adequately protect them from being retrievable by students
other than the intended recipient and b) to which extend we need to
provide long-term storage of previous assessments.

# Server-side submission handling
This section contains a description of the various components on the
server which handles the assessment of a submission.

## Defining assessment units on the server
An assessment unit is responsible for the entire assessment of an
assignment, that is, it includes all dependencies and utilities
required to execute the assignment code and make an assessment of
it. As per this definition, one assessment unit is required per
assignment. Assessment units should be extensible such that an
assignment can inherit from or overlay a course.

An assessment unit contains:
* Course/assignment metadata used by the queuing daemon to classify
  and process submissions:
  * Assignment name
  * Course name
  * Resource limits
  * Container requirements (which containerization technologies are acceptable?)
  * Preparation recipes
  * Assessment recipes
* Course/assignment image which holds the runtime dependencies of
  assignment code and assessment utilities
* Code for performing the assessment of an assignment

Assessment units are prepared by TAs or course lecturers and uploaded
in advance of an assignment being given to students.

## Server queuing
After an assignment is received by the server it is first picked up
a queuing daemon. The responsibilities of the queuing daemon are
* Keeping track of the entire life cycle of an assignment
* Classifying a submission and assigning it to a matching assessment
  unit depending on the URL on which it was received.
* Scheduling assignment assessment depending on one or more of
 * Current system load
 * Current assessment throughput
 * Priority of the assignment. A parameter for determining the
   priority of could be the time remaining before the submission
   deadline.
* Unpacking the assignment and setting up execution environment
  (mounting filesystems, etc...)
* Containerization of preparation (e.g. compilation) and assessment
  processes.
* Capturing the assessment from the container and returning it to the
  student.
* Honoring upper limits for assessment resource consumption, in
  particular, the longest wall-clock time a process is allowed to run for

The daemon should operate as a well-defined and autonomous entity
which uses a well-defined API for engaging with other entities. In
particular, we need to provide an interface which allows the
containerization-phase to be independent and pluggable such that the
technology for containing and assessing user-submitted code can easily
be exchanged and replaced.

The design of the daemon could mimic that of a classic forking server
where scheduling and classification is handled by the parent process
and the specifics of a submission is handled by a child process. The
children could also be preforked creating a producer-consumer
pattern. Starting one child per supported hardware-thread is probably
a good starting point from a performance point of view, but real-world
benchmarks are needed to determine when assessment throughput is
maximized. The actual optimality condition, however, will probably
depend the resource consumption of actual assignments that we are
assessing.

Depending on the language and framework used for implementation,
user-space lightweight processes scheduled on top of hardware threads,
where each assignment is started in a separate process, could also be
a viable design model.

Resiliency of the daemon is a core concern and it should be able to
handle fatal errors in its children any impact on other assignments
currently being assessed or its ability to continue to accept
assignment assessment requests (erlang style).

## Containerization

Since the nature of the assessment system requires execution of
untrusted arbitrary code submitted by students, we need to provide an
execution environment in which there is no possibility, intentionally
or unintentionally, of such code gaining access to privileged data
including submissions by other students, the assessments of other
students submissions or the answers for and assignment.

A number of different solutions for containing untrusted code exists
and following the design goal stated in the previous section, we want
the overall design of the system to be independent of the container
technology used. Therefore, we need to design an interface which
ensures that the method of containerization is opaque to the
assessment scheduling daemon. This means that we need to provide an
abstraction layer which provides a uniform API for invoking assessment
of an assignment independent of the underlying container technology
used.

This poses several challenges, especially with regard to how we make
the assessment units container agnostic.
