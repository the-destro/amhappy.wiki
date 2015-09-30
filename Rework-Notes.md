# Implementation Notes
## Current State
Right now the current Amhappy is a marginal POC. It doesn't track the state of the daemon; it uses an old restricted version of compose; it relies on the nginx-proxy image for some of the "best" features but the dependency is implicit at best. 
## Future Direction?
So my current thoughts about what works. I really have liked the idea of a solid structure for the traditional web app

1. DB
1. Code
1. Application Runner

I also have liked the idea of named vhost routing. It has worked well for alpha sandboxes and passably for 