# Implementation Notes
## Current State
Right now the current Amhappy is a marginal POC. 
### What Doesn't Work Well

1. It doesn't track the state of the daemon
1. It uses an old restricted version of compose and its private API's
1. It relies on the nginx-proxy image for some of the "best" features but the dependency is implicit at best
1. The NGINX config seems to cause some very annoying caching issues
1. nginx can only do well as a http proxy.

This list is obviously apart from the bugs in the system itself. 
### What Works
So my current thoughts about what works. I really have liked the idea of a solid structure for the traditional web app

1. DB
1. Code
1. Application Runner

I also have liked the idea of named vhost routing. It has worked well for alpha sandboxes and passably for developer environments. While I have enjoyed the emergence of things like weave and kubernetes it seems like there would be substantial development work needed in order for it to fit this model.

## Roadmap???
Yes I love roadmaps. So, current idea is this:

1. Integrate more tightly with compose: instead of using the internal API's use yaml files and the extends to handle the vhost configs. This would involve removing CouchDB as a req
1. Use HAProxy instead of nginx. This would allow for routing to db's and other containers instead of just the web frontend
1. Craft a script to watch the docker socket for events and generate the HAProxy Config
1. Add in managing the proxy to the GUI
1. ReWrite the angular app using ui-router

