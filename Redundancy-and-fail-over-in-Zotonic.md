## Introduction

For required availability we want to make it possible to handle soft- and hardware failure without downtime exceeding 5-15 minutes in the worst case.

This document discusses ways to meet this goal. We will also discuss options for upgrades of the software.

## Causes of downtime

To be able to withstand failure we first need to discern the reasons of downtime.

In order of frequency/duration we have seen before, the causes are:

 1. Errors in the application software leading to crashes of the site or overload of Zotonic.
 2. Software updates leading to incompletely restarted sites or temporarily system overload.
 3. Errors in the core of Zotonic.
 4. System software, hardware, or data center failure.

Cause 1 can be resolved by better study of the error logs and removal of the causes. Redundancy or failover might not help for application errors as the error might just crash the redundant server as well.

Cause 2 can be minimized by changing the way the software is updated, and use of hot fail-over to an updated system (or container) for bigger upgrades.

Cause 3 can be resolved in the same way as cause 1.

Cause 4 needs redundant systems and fail-over to other systems.

## Scaling issues

Most web applications can be split vertically. This redefines scaling issues as coordination between federated servers. A subset of this problem is the handling of hot or cold fail-over of sites between servers.

## Application errors

We have agreed to collect log files and have a thorough study of the files during moments leading to downtime. There must also be active monitoring of the logs to flag any unusual behavior of the systems.

Another important point is to have better (load) testing, which must include inspection of the log files.

## Updating servers

There are two kinds of updates:

1. Small, frequent, updates of css, templates, and Erlang files.
2. Complete releases of interdependent software packages (be it system software, Erlang OTP, or a complete upgrade of the Zotonic and/or Ginger versions.

It is important to make this distinction, as both updates have completely different dynamics, use cases and requirements.

The first, smaller updates, can easily (and safely) be supported by releasing via Git and setting hooks on the server to pull new versions of the site. Zotonic itself can then load new versions of files. This is ideal for the use case where the team closely works together with the customer in fixing smaller issues on a live site.

The second kind of update, larger system updates, is where downtime can occur. This kind is similar to the problem of a fail-over of the running system to a second server.

## Minimizing impact of updates and site restarts

Currently if a site restarts then all templates need to be recompiled, and sessions are lost. In Zotonic 1.o the templates are able to survive restarts, which removes a CPU spike after restart (also for updates of translations or a base template).

To let the sessions survive a restart we can keep track of the session-id and the essential data in separate tables so that we can restart the session when needed. This needs some coordination from the client to restart the page-session and MQTT subscriptions.

In fact, such session-restarts are similar to session-restarts after moving a site to another server.

## Fail over, hot and cold

For a failover we have the following things to take into account:

1. Consistency of data, is the database on the new server up to date? Are user uploaded files copied?
2. User experience: can we move sessions over without interruption?
3. Core functionality: can we ensure that background tasks are not duplicated?
4. Routing, DNS changes etc. If we have a controlled fail-over, can we proxy the requests between the servers?
5. Who decides which server is "in charge"? Implement a quorum, or have some oracle (the latter will introduce a single point of failure...)

For 1 we need to study what database replication strategy is the best. There are known solutions. Within a single data center we can opt to not replicate but trust on the redundancy of the PostgreSQL server itself.
Between data centers we will need replication. In a controlled take-over we can have the new server request any missing files from the old server.

For 2 we can have a hot standby server recording all sessions with the metadata. This metadata can be used to restart sessions, similar to session restarts after a site restart. In a controlled take over it is possible for the new server to fetch session data from the old server and continue without concern-able interruption.

For 3, background tasks, in the case of a controlled take over we can pause all tasks before starting them on the new server. In case of a forced take over we have to hope that the old server is indeed down and not living inside some net-split (which is a problem anyway, see point 5).

For 4, if the servers are working in a federation then they can handle the DNS and proxy any mis-routed requests to the correct server.  If the servers are behind a load balancer then the load balancer can decide how to route and which server is alive. Note that it must be prevented that the load balancer quickly switches back and forth between servers.

For 5, consistency in the master selection of the sites. For a controlled take-over this is clearly decided by the operator doing the upgrade. In the case of a fail-over on a LAN we can ask the load balancer how traffic is routed, and decide from there which server is the master.  More difficult is the situation of a take-over between data centers (WAN), there we will need a quorum or a system like LASP to decide which site is running where. Load balancers can be an authoritative source of input for the quorum/LASP, so we can define the WAN case as generic for the LAN case.

