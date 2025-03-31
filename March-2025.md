## Meeting 3/3/25

[Recording ](https://drive.google.com/file/d/1eYY_Mb5VeAmTDj7v7HQI3wX-Y6YdmUvH/view?usp=drive_link)

## Meeting 3/4/25
[Recording](https://drive.google.com/file/d/17zrH7KPFg1HjqttPQ4T4ZEPQ5iVH7z1J/view?usp=drive_link)

- Thomas’ to do list
    
![image](https://github.com/user-attachments/assets/d00d906b-d8aa-4bde-b2f2-8b799857fe55)

    
- Alperen prepared a flight test report template
    - will upload to github
    - not complete yet and can update
- Alex’s sim project
    - Parallel sim for quiver and spearhead
    - optimize motion trajectory
        - pairs with Kellan’s mapping work
            - paths aren’t optimized so we would fall short
        - wouldn’t be just linear lines between waypoints
    - optimized paths can be applied to companion PC
    - will test on a sim and run those paths
        - iterate and improve
    - will incorporate CAD models
    - Multiple scenarios
        - empty system to fully loaded
    - not related to stability analysis
        - just pure simulation
    - Currently only working in Python
        - still needs to do more work before it is applicable
    - still in investigation state and will apply for a grant
        - not related to one project
        - can be applied to spearhead or quiver
            - more application for spearhead for efficiency
            - at the moment, mission planner waypoints are sufficient
- Julius conducted a test flight
    - will insert links of video
- Erick provided data on battery SOC and discharge curve estimates
    - Thomas will also do some testing where he compares the voltage before and after short flights
    - Looking into preparing a script that will calculate SOC via Coulomb counting
    
    ![image](https://github.com/user-attachments/assets/d792c5c0-c9ff-4ccd-b8c9-2147a8e84382)
    
- KBM structure overview at 58:00

## Meeting 3/5/25
[Recording ](https://drive.google.com/file/d/1_RJW5IFbpL2McwQy2ZafN7dQtSoc2d69/view?usp=drive_link)

- Thomas will be at the ranch today
    - plans on staying the night to get a lot of work in
    - will wait on Zeynep for autotune
    - charger ordered on alibaba with air shipping
        - should arrive next week
- Alperen has created Project Quiver Test doc
    - Designation ID for different aircraft
        - aircraft log book
            - each aircraft can have log book where we can see any changes happening to the aircraft
            - total flight hours
            - failure logs
            - will help us differentiating different flight environment
- PR started for Julius’ PDB grant
- Decentralized testing campaign
    - regardless of one workshop we can make this work
    - How will we have a lot of drones from a lot of contributors?
        - does it fit with our central manufacturing ?
    - we can offer Arrow tokens for people submitting flight logs
- Engineering Report
    - currently forked in Alperen’s repo
        - Everyone can commit their changes to Alperen’s repo
    - Spearhead report is only there as a reference

## Meeting 3/6/25
[Recording ](https://drive.google.com/file/d/1gRD6AJpJFwPfK2Zvj49RU39juFZ3NYCR/view?usp=drive_link)

- Julius has re-submitted PR for Quiver PCB design
    - will include zip file
    - Thomas has ordered the parts for the PCB
- Too windy for testing today
- We had plenty of flights yesterday
    - only one crash at the end of the day when landing
    - logs have been uploaded
    - We had a lot of issues with compass disagreements
    - Zeynep will review the logs tomorrow
    - battery connection parameters enabled
        - worked pretty well and the voltage isn’t being affected while under load
    - Can conduct another endurance test after compass calibration and auto tune
- Engineering Report
    - we need to set a due date for the first draft
    - no need to do any spell check or CLA signing
    - must be in markdown
    - Create a fork from Alperen’s repo
        - then create a PR to merge into Alperen’s repo
    - Add files into asset folder/0001
    - Github alignment channel started
- Experimental Quiver frame (3D Print)
    
    ![image](https://github.com/user-attachments/assets/dc85bf9b-0e01-4057-bb6d-22081a7d4427)
    
    - motors a 30cm away from housing
        - Ramy can create dummy arms
            - needs to decide where to place point loads
    - circular tubes instead of square
    - static analysis
    - Surface for battery load
        
        ![image](https://github.com/user-attachments/assets/2f5c35f6-0ebb-4a4d-a73f-a5887f802685)
        
        - Downwards force
    - Ramy will upload to fusion once the final CAD file is ready
        - can have results ready by Tuesday the latest
    - Alperen will discuss with Julius the possibility of using Potato as PT2

## Meeting 3/7/25
[Recording](https://drive.google.com/file/d/10H5gzFcYlLNShut2IOOhgT1Mq3L0pK3H/view?usp=drive_link)

- Julius has been paid for PCB design
    - PR merged and branch closed
- Flight logs
    - they were not uploaded so Zeyenp could not review them
    - Unsure if Thomas has his own branch
- Project creation doc is being updated
- Please remember to work on Engineering Report
    - Rough draft due on Tuesday
- Erick needs to work on Manufacturing guide for wiring and harnessing
- Ramy will finish FEA by Monday or Tuesday

## Meeting 3/10/25

[Recording ](https://drive.google.com/file/d/1_B3QnWxb1-LEkeU0DmWTEK0KIkszjju4/view?usp=drive_link)

## Meeting 3/11/25
[Recording](https://drive.google.com/file/d/150tr1n5r7puj4XMssw3BdfhHVqz_iq5K/view?usp=drive_link)

- Linear FEA results appear misleading
    - non-linear results appear similar
    - will try increasing load
- Second simulation
    - looks worse without the motor beams
    - appears to fail with just force being applied to cockpit frame
        - not even representative a 3D printed model
    - Suggestions to give counter forces at the fixed point (?)
        - 100% match to the other values
            - if you pull down 100N you will also have to pull up 100N
        - will show stresses in the upper part and lower part
        - changing fixed points will give better results for top an bottom
    - Ramy will do another simulation and leave updates in the chat
- Flight test recap
    - 3/10/25 Flight report available on github
        - swiss cheese aviation accident where all the wrong things lined up
            - last calm day of the week so it was a rushed test
            - battery wasn’t fully charged (3.9V per cell)
            - new landing feet installed but not secured
            - ground compass heading off by about 30 degrees
                - did okay during flight
            - put in autotune after position hold
                - then received bad batter warning
            - placed in position then autotune for landing
                - then tipped over
                    - forward momentum on landing caused it to tip over
                - need to land in autotune mode in order to save gains
                - gains can be viewed in the logs so we can manually add the gains without landing in autotune (lesson learned)
        - won’t need to retest with autotune
        - try a different radar altimeter that has higher resolution
            - would help with having a softer landing
            - Julius has used Lidar and had good experience
        - windy today so might not be good for testing
            - also windy tomorrow
            - potential test on Thursday and endurance test on Friday
- Engineering Report
    - all PRs are being merged but haven’t been reviewed
        - Zeynep will be including stability analysis and her sections later
    - Will review all sections by Thursday and leave feedback
        - second draft will due by next Monday

## Meeting 3/12/25

[Recording ](https://drive.google.com/file/d/1DAI9N-lnDMVazxYHhUJw2MpSS037HVc6/view?usp=drive_link)


## Meeting 3/13/25

[Recording ](https://drive.google.com/file/d/1ExNtDQYDcxkPZj_lyeyBeIX0wvcABPeq/view?usp=drive_link)

- Thomas might fly today at the park in Marfa
    - a few maintenance task need to be taken care of
    - charger has arrived and charged one battery to 4.25
        - will try charging multiple batteries at a later time
    - Later today, approx in 5 hours
    - If we don’t fly today we’ll fly on Sunday
- Discussion on how to edit engineering report
    - google doc
    - Gitbook
    - Suggestion is to read on github and leave the comment on the google drive
    - Second draft will be final review and due by Thursday
        - comments are due by Monday
    - Report looks pretty good so far
        - we can add another section for flight test
    - No CFD conducted because performance wasn’t the highest priority
        - PT2 and PT3 will have some for forward flight
- Onshape FEA simulation
    - issues with the symmetry of the aircraft
        - might be because the simulation is still in progress
        - design is using mirror feature for frame
        - might be a workspace issue
    - KBM will continue working on this and do an addtional iteration
        - will be tested again in Fusion
        - needs ideas and feedback
            - should he close the top surface
    - overall thoughts
        - hard to print
        - will be heavier and expensive to order
        - the more we learn about the design, the less likely it seems we will build it
        - if we can change the bottom of the frame to something more sturdy would be a good direction
        - we should be seeing a safety factor of 4 on a static analysis
- No pushback from team on using Potato as PT2 of Quiver
- Troubleshooting GPIO
    - unsure of a solution
    - EMI might be causing some voltage spikes caused by ESC transients
        - this would damage the PIxhawk pins
    - Can we use anything on the telemetry air unit?
    - We can manually plug in the cable to the 5V PWM line
        - not very safe
    - factory reset Pixhawk

## Meeting 3/17/25

[Recording ](https://drive.google.com/file/d/1X8VyUTJMBrHzmsiPkxZOK-grzBN6hGbf/view?usp=drive_link)

- Alperen found storage 40 minutes away from home
    - will use for Feather components and other plates
- Project Spearhead discussion
    - [Discourse](https://dao.arrowair.com/t/project-spearhead-use-cases-market-potential-strategy/114)
- Project Quiver Timeline
    - We need to redefine our timeline
        - adjust budget accordingly
    - Potato can be delivered with documentation by the end of the month
        - adapter PCB needed in order to have this design to work with Potoato if used for PT3
    - embedded killswitch
        - can create a separate PCB for battery connectr, fuse, and SSR
            - have two bus bars that connect to other PCB
    - Open Source structural components
        - we will need to design OS foldable arms and landing gear joints
            - can it be more affordable to use a 5 axis CNC than ordering these parts?
                - Purchase part is $20
                - Could get a quote from JLCPCB to see what the cost would be
            - is 3D printing an option?
                - Aluminum base is poorly designed
    - custom battery packs
        - not possible to be ready by the end of May
        - unsure of Kevin’s deliverable and Julius’ time availability
        - not enough information known about current battery
            - unsure about endurance
            - pretty heavy
    - What are the changes that we want to see in PT3?
        - we need to justify why we are building a PT3 or PT4
        - Changes from potato to PT3?
            - weight reductions, stronger than needed
            - bottom plate aluminum can be thinner (2mm)
    - Foldable landing gear
        - should be easy to add with one connector

## Meeting 3/18/25

[Recording ](https://drive.google.com/file/d/1FMifZ2S_Yt75pt8_xu2NYsuyNJy2u0Mm/view?usp=drive_link)

- Thomas will add diode to Pixhawk GPIO pin going to Arduino
    - weather will be calmer after Thursday so we may have some test flights
- Quiver timeline
    - [Spreadsheet](https://docs.google.com/spreadsheets/d/1t-GBQk69kEE0CEsSkVinIXmnXHUMR59lJ7NfzeQ919M/edit?gid=1709744959#gid=1709744959)
    - PT3 design freeze by end of May
        - we will do a lot of testing in April
            - hoping for 20 hours of test data from PT1 and PT2
        - PT2 design docs will be done by end of week
    - PT4 objective
        - goal is to get close to production model
            - heavy feedback from testing campaign
        - ready for customers but will be modified based on our testing
        - living prototype and we won’t have a design freeze until we feel ready
            - DJI level design
            - “Can’t trust what customers say, trust what they do and spend their money on”
    - Maintenance guide
        - we will need to do some life cycle testing for ESCs and motors
    - additional access panels in the cockpit
        - can make maintenance easier
        - will have to finalize airframe design with improved accessibility
    - Design for manufacturing (DFM)
        - figure out supply chains and get ready for production
    - End of October the final product will be ready
    - Thomas will start forum post to get specs for testing campaign software
    - Decentralized test campaign will not be included in budget
        - will be a separate economic analysis with token incentives

## Meeting 3/19/25

[Recording ](https://drive.google.com/file/d/1ptzPWRpczGa_ofmE35kjnZ4nA76Yoojc/view?usp=drive_link)

- Thursday through Sunday will be perfect for test flights
    - Thomas is planning on being at the ranch
- Diode installed on line between Pixhawk and PWM 2 for PCB
- Engineering Report
    - second draft is due tomorrow
    - Erick will add comments in later today
- Kevin is still working on an update for the custom BMS
    - can be made compatible with 14s with some modifications
- Julius plans to fly Potato in April

## Meeting 3/24/25

[Recording ](https://drive.google.com/file/d/1lezVfRzzfW_CHBSbZE-yJUPkOOUKEcJm/view?usp=drive_link)

- Thomas placing mouser order for remaining Quiver PCB components
- Thomas and Kellan completed a lot of testing this weekend
    - a lot of waypoint missions were completed
    - successfully dropped peanuts
        - needed to add a  one second pause at each waypoint
    - Issues
        - losing altitudes while doing maneuvers
            - during position hold mode (while braking) and waypoint
        - braking is slower than desired
        - ground resonance
            - might be due to landing gear
        - Zeynep will review logs
- Stability analysis grant
    - need to submit stability analysis information note
- Zeynep will add missing section to the engineering report
- 2nd draft of engineering report due by Thursday
- Project Quiver proposal will be live in 23 hours
    - will meet throughout the week to determine people that will be on the team
- Julius working on documentation for Potato this week
    - pending approval from GBC
    - will also prepare video explaining the build
- 3D printed cockpit
    - KBM was AFK
- Battery updates to quiver
    - want to be able to push back further
- Adding a second downward facing camera
    - can plug into SIYI receiver
    - place underneath brush bullet?
    - would need to modify existing attachment interfaces
        - use ethernet
            - 4 pins for comms
- add new sensor for softer automated landings
    - can use lidar
    - hard to judge performance based on Julius’ flight
        - more insights after testing in April
- Thomas will be at the ranch Wednesday morning for more test flights

## Meeting 3/25/25

[Recording](https://drive.google.com/file/d/1aYPfL9ThMR7bu87Ju5wrnK9QqgiyWXb8/view?usp=drive_link)

- Modified document for Quiver created based on Feather
    - tracking responsibilities in the team and things that contributors have worked on
    - [Contract Template](https://docs.google.com/document/d/1iQ_rvHpTrIaF-Gj9j-dtAtoxr1HGnQhBguZCjFfzKP0/edit?tab=t.0#heading=h.aczyuw2yex2w)
    - Will have calls Thursday - Saturday to review responses
- PT3 cockpit modification
    - based on FEA results
        - the edges on the lower part were not strong enough and the motor arm connectors were too strong
        - add support to the edges of the lower compartment
    - KBM will work on it ASAP
        - re-run FEA and then create info note on the process
            - what worked and what didn’t worked
        - we can reassess after the results
    - Suggestion to separate into multiple parts
        - shouldn’t matter because FEA is failing at the moment
    - Still no set PT3 concept
        - we can compare different filaments once we decide on structure
- Flight Mechanics
    - section added to the engineering report
    - Alperen has merged the section
    - Zeynep will upload the information note today
        - grant will be closed and paid
- Propeller swap
    - should we switch to KDE or some other carbon fiber props
        - KDE bigger with a different pitch
        - issue with not enough RPM produced at a certain torque
        - could the motor get over heated due to being pushed too hard
        - use eCalc for research
    - will need to conduct a bench test to see the effects
    - we have motor data and prop data that we could try trusting
    - Deeper discussion to happen on Thursday

## Meeting 3/26/25

[Recording](https://drive.google.com/file/d/1uE26fUx6mo8_onhnL_Xih2bGWUVhQvIB/view?usp=drive_link)

- FEA running for updated structure
    - still unsure of how to separate and print in parts
    - real time FEA speeds up design process
- Thomas and Ben are at the ranch
    - will conduct some test flights
        - endurance test
    - flight demonstration with final PID tunings to get Zeynep’s opinion
        - agility
        - braking problem
- Review thoughts on attachment interface
    - different connector
    - higher voltage
        - allows attachment to determine voltage required with their own voltage regulator
    - 4 pin ethernet
        - can stream from different cameras on this bus
    - 2 pin CAN
    - 2 pin 54V and GND
    
    
![image](https://github.com/user-attachments/assets/77604387-a6b1-49e1-8779-1f42d58ebde0)

    
## Meeting 3/27/25

[Recording](https://drive.google.com/file/d/1R6GyUzXhNywqN2IFvTrQ81jjhSwJSwTg/view?usp=drive_link)

- RJX order will arrive 5-10 days after shipment
- Need everyone to submit their application for the new project system
- PT 1.5
    - will replace with new “PT2 PCB”
    - redesigned enclosure to accommodate battery placement
    - hopeful to flying in the next couple of weeks
    - goal is to still get 20 hours of test flights between PT1 & PT2
- PT2 documentation
    - engineering report finished
    - working on assembly instructions and other files mentioned
- Goals for April
    - we will create task around that
    - we should all plan what we want to discuss for the working sessions
        - we want to do a better job compared to what we have done in the past
- Propeller replacement discussion  (start of recording)
    - heavier and made of plastic
    - Hobby wing propellers are 24 x 8
        - overall weight:
        - propeller with couple: 104g
    - [KDE 24.5 x 8.1](https://www.kdedirect.com/collections/multi-rotor-propeller-blades/products/kde-cf245-dp)
        - 70g @ $255 per pair (4 blades total)
    - [MAD Motor 24.2 x 7.9](https://mad-motor.com/products/fluxer-carbon-fiber-folding-propeller-242x79-inch?VariantsId=10173)
        - 93g @ $279 per pair
        - price might be lower if we reach out to them directly
        - Julius will reach out to them and get more performance data
            - will order and test out after project approval in April
    - [T-Motor 24.2 x 7.9](https://store.tmotor.com/product/folding-carbon-fiber-24_2x7_9-prop.html)
        - $283 per pair
        - fits the propeller hub of the motors we have
    - We can use the hobbywing hub if the propeller hubs don’t match our motors
    - Can our motors spin the KDE propellers because they may be short on torque
        - shorter propellers might be too inefficient
    - using current data and calculate the power data
    - alternatively we can modify our test bench
        - test bench might be too big for this setup
        - we would have to either extend stand with a beam (1m)
        - might be better designing a new test bench
- Oscilloscope
    - unsure if it is worthwhile
        - would’ve given us a definitive answer on if there was any transient effects on the PDB
    - [Alex’s Pick](https://www.picotech.com/oscilloscope/2000/picoscope-2000-overview)
        - affordable, lots of features, and portable
    - [KBM’s Pick](https://www.keysight.com/us/en/product/DSOX1202G/oscilloscope-70-100-200-mhz-2-analog-channels-waveform-generator.html)
    - we will hold off on buying one for now
        - will purchase next time we mention one
- SkyRC PC3000 charger issue
    - maybe we should try doing a firmware update
    - we select LiHV mode but cells will not go over 4.25 when charging
    - KBM believes we may have a wrong setting
    - English manual shows up on Chinese website as well
- Reminder to submit application for Project Quiver

## Meeting 3/31/25

[Recording](https://drive.google.com/file/d/1rGult9k-Egm_cl8doMnYzL55lXoqUYCl/view?usp=drive_link)