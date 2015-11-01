Ian made some good points in the feedback he gave, though we actually coincidentally fixed many of the issues that he raised in the sprint on Friday.

1. I've rearranged the files into a more horizontal inheritance pattern:

`main <- init <- game <- UI <- AI <- world_generation <- game_objects <- generic`

    Though, this has little effect on the project at the moment.

2. I think we spent a fair bit of time fixing the various bugs with SDL and windows on Friday. Most of these should be fixed with the internal version of SDL2 that is bundled into Prototype at the moment (I know I've fixed the winapifamily.h bit for both the 64x and 32x versions). Also, now that the project will build both versions flexibly people should be able to work out what versions they will need to build and compile fairly quickly. As far as I know, there shouldn't be any differences in the actual program itself so so people can develop fairly safely at home and in the labs.

3. Ian wants us to develop a platform independent makefile, which my googling seems to suggest will be difficult if we need to have all three of Linux, 32-bit windows and 64-bit windows in one file, as there's not actually any way of making a makefile tell whether you're on 32-bit windows or 64-bit windows. 

    One alternative which I've partially implemented already was to have seperate makefiles for 32-bit and 64-bit windows, and once I'm in on monday I'll get a lab version working (hopefully) which means even though there isn't one makefile building it everywhere, we have different makefiles for all the platforms that we need. We probably could get a single makefile working for every system, but I don't know whether it would be worth the time at this point (and it would make the makefile more difficult for people to understand!).