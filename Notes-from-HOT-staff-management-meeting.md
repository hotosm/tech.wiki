Below are some notes, pictures, and a sketch that resulted from the tech discussion at our HOT management meetup in DC that we held in December 2017. Also previously posted in `tech-internal`.

This is an initial take on ideas and direction for how HOT can improve and evolve technical tools and community. See issue https://github.com/hotosm/tech/issues/111 for discussion or post questions. 

****

On the tech side of the discussion, we focused on three main conversations: 

1. Discuss and brainstorm initial ideas for near-term and longer-term strategy that we can share with a larger group of people for input and collaboration
2. Dig into the near-term needs to support projects
3. Discuss processes for managing technical projects

## 1. Brainstorming strategy
From @smit1678 - I walked through some initial ideas around how I was researching and thinking about our strategy. I've started out thinking about this through problems we've solved (or sort of solved), problems we need to solve in the near-term, and where do we want to be in the future. This isn't a complete review but a quick pass at some overarching items within each of these categories. My goal was to help set some initial thinking for us. 

![tech-strategy](https://user-images.githubusercontent.com/796838/33998180-64d4f974-e0ac-11e7-94cb-22f865832f4e.JPG)

Key points that we discussed: 
  * The future of "tasking" needs to start to think more about how do we update the map instead of just thinking about how do we remotely map unmapped areas. 
  * There are many near-term items that we can start to do to test out ideas. Experiment with things - everything from integrating ML into remote mapping to learning how to do tasking in the field with MapCampaigner. 
  * Data quality was something we also discussed as a big priority for HOT to get right with volunteers

An interactive version of the whiteboard is here: https://docs.google.com/drawings/d/1-3o9BVqeHLX9Zc11xKteleclwLb1Ucx4bPzGTtfwK9k/edit?usp=sharing. Make comments, help fill this in. 

**Items we listed for follow up:** 
  * Dig into this more. Scope out more of what we where we want to be in the future. 
  * Create some subgroups to dig into these ideas. We need to start to organize on the machine learning front - bring together interested parties and provide them with leadership around use cases. 

### 2. Near-term needs

As a part of thinking about near-term needs, we wrote out our mapping workflow on the whiteboard and started to discuss what are the core tools and where are the current gaps or needs based on projects or ideas. 

![tech-workflow](https://user-images.githubusercontent.com/796838/33998177-63233a64-e0ac-11e7-9728-8ed7ecbe2339.JPG)

The photo shows the workflow at the top and then areas of improvement listed below each tool. 

Key items to pull out: 

  * some of these items are already being worked on / thought about through projects or other partners that we know of.
  * a big gap are some of the needs for the Tasking Manager and OAM are unfunded at the moment or need to be further scoped out
  * we need to break these out into separate conversations within each project to really involve more voices and surface the right needs. 

**For follow up:** 
  * move the conversation within each tool to Github to make sure needs are captured as well as start to prioritize. Need to help outside groups see what are the needs and how they could potential contribute. 
  * look to leverage existing projects or other partners to do development on the identified needs

### 3. Processes

To start to work on our near term needs, we discussed what do we need to do internally to help us move towards that direction. Key points: 

  * Build our team more. I've talked about this a little bit but a key part of helping move forward with the direction is having a solid team (paid staff and volunteers) that is working and collaborating together across our tools and projects. Everyone who is involved directly on a tech project has a role to play in how HOT oversees our tools, provides leadership in helping develop roadmaps and use cases for improvement, and collaborates with outside groups. This starts with all of us and we need to each step into functions to help us run as a solid team.
  * Processes and guidelines. This isn't just for us internally but for us to leverage what is created outside of HOT. If we can lead with how you do good humanitarian OSM tech, then others will participate. This also relates to building a team. By working on some our processes, we can better work on implementing them across our tools and projects. 
  * Harden our infrastructure. This is a combination of finishing the infrastructure as code work that was started with implementing configuration management with Terraform, but we need to take this further and implement more automated build and deployment processes. This has worked quite well with the new Tasking Manager. 
  * On the community side we’re thinking two core things: 
    - building our volunteer base. Both with ideas as well as support. Support with code contributions but also general participation in the tool — from content, to understanding build and deployment to provide emergency support. 
    - build more partnerships for collaborating. We have collaborated well in the past but I want to work on solidifying ways outside partners can collaborate with us more. This could be helping partners understand our priorities and needs better, or it could be working with another partner on an initiative like machine learning, or it could be going after some unsolicited funding together with a partner. 

**For follow up:**
- Some of this has started with using this repo and the `tech` repo more
- Start documenting other processes like: software development and our principles for how we approach development and what @mataharimhairi is getting started with resource for project managers https://github.com/hotosm/tech/issues/95
