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