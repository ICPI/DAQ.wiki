# January 28, 2019

Attendance <br/>
Phone: Leigh, Josh, Katya, Katie <br/>
In Person: Shazad, Brittney, Pooja, Aliyah, Anu, Nicole, Stephanie, Imran, Shaylee, Dereje, Mala, Faith, Jasmine

Agenda for 01/28/2019
-

- **New format for MSD – timeline and implications** [https://github.com/ICPI/DAQ/issues/48](https://github.com/ICPI/DAQ/issues/48)
  - Feedback from those who looked at the new format
  - Will generate one or two site level datasets in new format **(ACTION: Stephanie)**
  - Most people are updating scripts and not tools, since the change is just the period columns
  - Summary of Updates
    - Updates needs to be shared with ICPI community ** (ACTION: Jasmine)**
    - Org hierarchy updates are happening ** (ACTION: All members need to review)**
    - Age fields are getting new names
    - Results/status field
      - Status HIV. Status TB. Status, Status CX
  - For the new structure of the dataset, how should individuals submit feedback?
    - Submit a ticket [https://datim.zendesk.com/hc/en-us](https://datim.zendesk.com/hc/en-us)
    - There is an issue with the OVC\_SERV total numerator  ** (ACTION: Katya to submit ticket - Stephanie to review)**
  - Does anyone use the reports for in country tools?  **(ACTION: Pooja to share)**
    - Who is downloading the daily OU/IM/PSNU/IM
    - Zambia uses it for their processes, who else?
    - Use the report - then review to see if it is
  - Will set up a webinar during the Q1 cleaning period - doing an overview of the new structure **(ACTION: Pooja)**
    - Offer TA around finding resources to update scripts
    - April 1st is a good date to plan the webinar  **(ACTION: Pooja)**
  - On April 1, Daily Genie and  MSD will be in different data structures during the data entry period for those 6 weeks.
  - Genie, MSD,  and Daily will be different

- **MSD current known issues**
  - OVC - see above
  - Summary of other known issues at FY18Q4 [https://github.com/ICPI/DAQ/issues/49](https://github.com/ICPI/DAQ/issues/49)

- **Genie recommendations – future of Genie**
  - MSD getting rid of MCAD and using coarse age
    - Use age to filter your data for a particular indicator instead of having to use both
    - MCAD is now gone, you need to pick the new age groups
    - Prevents people from entering both fine and coarse at a site, but any one OU could have both
    - They roll the fine up to coarse
  - Genie Filters: You will have more pulls per country
    - The indicator filters are dependent on geography
    - Selections reset - it would be nice if the indicators didn&#39;t reset each time  **(ACTION: Stephanie)**
    - Add a feature to &quot;retain these filters&quot; similar to what is done for OU in Pano   **(ACTION: Stephanie)**
  - PMTCT EID denominator  change
    - The denominator starting in FY19 is complicated, it is the aggregate of PMTCT stat pos and one of the HTS test modalities post ANC 1
    - Can we autocalcualte ?
    - Program sign off is - Kristine Clark, Ebonnie, Kristin Roha
      - It was a global ticket and it never got rectified
      - They didn&#39;t give sign off so it is on hold
      - Reach out to Clark, Roha, and Ebonnie to advance the issue  **(ACTION: Katie)**
  - PMTCT cascade
    - Some indicators have been turned into total num and total denom, but there are a few that require several layers in pivot tables
    - TB tends to have a similar cascade, maybe they can be harmonized
    - Move some of the other indicators into a total numerator status as well
  - Is it possible to add SNU 2 to the dataset?
    - Leigh will submit a ticket  **(ACTION: Leigh)**
    - Kenya and Rwanda are affected
    - In some OUs PSNU and SNU1 are the same
    - Suggesting adding SNU2
  - There are some redundant columns in the dataset
    - Already removed them
    - Country name
  - Do a quick survey   **(ACTION: Pooja)**
    - Different type of users
    - Country teams
    - HQ
    - Country teams probably need fewer time periods
    - Annual trends dataset
    - Quarterly Trends dataset
    - Size, usability, etc.

- **Genie output functionality**
  - Genie future and next steps
  - Data access
  - Data quality
  - API
  - AWS cloud storage
  - Outstanding question - who owns the Genie on the PRIME side?  **(ACTION: Pooja)**

- **ER Dataset recommendation** s
  - MSD and ER harmonization
  - Stephanie  would like to  discuss a proposal to move to the MSD naming conventions to the ones in ER
  - Have a separate meeting to discuss MSD and ER  (take a look in March) **(ACTION: Pooja Stephanie, PET, Jasmine)**

- **DRT future changes**
  - Focus on Q1 indicators
  - Phase 2 - Q2&amp;Q4 indicators and any enhancements
    - Variance checks
    - Validation streamlining
    - Some indicators can be merged
  - Needs to happen soon -
    - Shazad, leigh, abe led last round
    - Shazad will take the lead on the next steps of the project **(ACTION: Shazad)**
    - If we need to deploy on April 1 for Q2
      - TB is already done
      - More testing to do
    - Any further changes would be a hot fix, will need a week or 2
    - March 22 and April 1
    - Need to know what the fixes are by early March
  - Variance Checks
    - Compares Q1 and Q2
    - We define a threshold
    - Loop in the stats people - ray and others, they are doing these analyses also **(ACTION: Imran and Shazad)**
    - Imran will lead the Variance checks conversation **(ACTION: Imran)**
      - Include Leigh and Jacob Dee in the conversations
- **DAQ co-lead transition** [https://github.com/ICPI/DAQ/issues](https://github.com/ICPI/DAQ/issues)
  - In the meantime, email icpi@state.gov
  - In the short term, the DAQ will be project based. For example, projects focusing on the DRT, Genie, MSD.
  - Use the GitHub repo to keep track of what is going on
  - Contribute without having to have a meeting
  - DRT project - create an issue **(ACTION: Shazad)** [https://github.com/ICPI/DAQ/issues/51](https://github.com/ICPI/DAQ/issues/51)
  - Variance Checks Project - create an issue **(ACTION: Imran )**
  - MSD new format - create an issue **(ACTION: Pooja)**
- AOB
  - Review SOW [https://github.com/ICPI/DAQ/wiki/Scope-of-Work](https://github.com/ICPI/DAQ/wiki/Scope-of-Work)


# May 1, 2018

• Reviewed changes to the MSD. If at any point in time you have other suggestions for improvement you can open a Github issue & use the labels "Structured Datasets", "Enhancement", and "Data Stream: MER"
### Confirmed changes to the MER Structured Datasets / Site x IM Genie Extracts:
* Adding a SiteName column. The SiteName column will use the following logic: 	
   * If facility then FacilityName else
   * If community then CommunityName else
   * If military PSNU then PSNU Name
* The typeMilitary, typeCommunity, and typeFacility will be merged to one column: SiteType
   * SiteType will have the following options: Military, Community, Facility, <null>
* Age column renamed -> AgeAsEntered
* Three new helper age columns will be added called -> AgeFine; AgeSemiFine; AgeCoarse
   * Additional notes on MCAD:
     * For MCAD rows, 15+ or <15 will be listed in the AgeAsEntered column. The AgeFine, AgeSemiFine, and AgeCoarse columns will have null values for MCAD disaggregates. This was done in order to try to minimize user error among people who use the AgeCoarse column for analysis
     * In theory you don't need MCAD for FY18 because data entry is now mutually exclusive across age bands. However, we did see one case where it is needed now (one specific IM in a country used an unsanctioned data entry method that allowed them to bypass the mutual exclusivity validation rule. We anticipate this will be a rare problem and they have been instructed to stop).
* FY15 & FY16 data will be removed from the standard MSDs posted to sharepoint. We will post FY15 & FY16 datasets separately as a "frequently updated historical data file." The frequently updated historical data files will be updated if: 1) there are structural changes to the datasets (e.g., new columns); 2) data element changes; 3) org hierarchy changes; or 4) IM changes/deletions that would impact historical data.
   * Will need to add offering assistance in joining the historical data file with FY17/18 dataset to the DAQ menu of services if there are field teams who need this data & are unable to join the files themselves
   * At a later date we can revisit whether it would be necessary to put out a special dataset around COP time that consists of FY15-FY18 APR results if that is something that country teams would find useful for planning purposes

### Additional proposed changes to the MER Structured Datasets / Site x IM Genie Extracts (still under discussion or not adopted):
* The way prioritization levels are produced in Current Prioritization columns will change. 
   * Currently, what is displayed is the prioritization level that corresponds to the most recent time period that an indicator was available for reporting results. For example, CARE_CURR stopped being reported in FY16 so the prioritization level in those rows refers to the FY16 prioritization level. However, TX_CURR is still being reported in FY18 so the prioritization level in those rows refers to the FY18 prioritization level. 
     * Moving forward, Current Prioritization columns will always reflect the current fiscal year's prioritization level (so in the previous example both CARE_CURR rows and TX_CURR rows will show the FY18 prioritization level). 
* There were some UIDs that are people feel are extraneous - Regional UID, mechanismUID, dataelementUID, and categoryOptionComboUID
   * Regional UID - agreed that this is probably not useful - Abe will ask GIS folks if they want it but if they are not then we can drop
   * Mechanism UID - This column is helpful in trouble shooting. We will think about this one & let people know if it will be dropped
   * Data Element UID & categoryOptionComboUID - is needed by DOD so these must stay in dataset
* Common prefix for mechanism-related variables so that they are easily grouped together. This suggestion is deferred because we think it might cause too much disruption in code, templates, etc. 

### Other business
* The systems team will begin working on incorporating IM level datasets and the PSNU x IM datasets as Genie extracts. Exact schedule TBD but it could be as early as Q3. We're hopeful that we could get them launched no later than Q4 though. Keep this in mind when thinking about best practices for designing tools. Are there templates we could make for teams to paste extracts into so they can update their own tools?
* Please see Github site and sign up for PALS course materials that you'd be willing to update for a 'travelling mini-PALS'. We'd like to have ready-to-go course content that people could use to do a 1 or 2 day mini PALS when they go on TDY. Courses we'd like to see included: MER Level 1, 2, & 3; Data Quality & Lifecycle Plenary; Triangulation/Integration Plenary & Hands-On Activity. What others????


# April 16, 2018
**Co-Branded Training w/ PRIME**

There are several trainings related to data systems & products that are upcoming or needed. People are concerned that the field is suffering from 'webinar fatigue' and that there will be poor uptake if we put out 3 or 4 webinars around the same time. Proposing doing one longer "shallow dive" webinar that touches on the following topics (maybe ~20 minutes each). We've identified some folks who will work on the various training materials:
1.  Group sets for DATIM pivot tables - Kristin
2.  MSD - site x IM extracts – Aliyah, Kristy , Abe, Anu
3.  DRT – Kristy, Imran, Shazad (need to confirm w/ Shazad)
4.  SIMS Structured Datasets – Audrey & Shaylee
5.  Financials???? (Jeff will let us know if he thinks there is anything needed on this topic)

Tentatively first week of May – TBD

Kristy will create Github tickets for each subtopic & organize them into a project on Github
	 
Because this will be a shallow dive webinar we will need to provide supplemental materials for each topic. We should aim to make supplemental video recordings, training materials, slides, etc. available at the time of the webinar  Needs to be easily consolidated set of materials. Can post these on sharepoint or possibly on DATIM zendesk site (like how PALS materials are posted)

**Feedback on Workplan from Leads**
* Action: Is anyone available to assist with creating the menu of services work plan?
* JD - We should be cautious about making open ended statements about support that DAQ can provide to field teams. Can we focus on basics first about training people on using Structured Datasets. Can DAQ take PALS curriculum & build it out so that most of the analysts here could go out to any field team and teach it as sort of a mini PALS anytime they go out on TDY?
* Even if there are some customized or unique needs we can have a core TDY package that goes out. Will need to coordinate with Leads & ICEE to figure out what that is. 
*  Maybe there’s a couple of quicker win country teams that we have relationships with already that we can go do this for
* We need to set realistic expectations of what we can accomplish on a TDY. Short term goals vs long term (several TDYs) dealing with larger long term issues like aligning data with MOH
* TDYs need tangible follow ups – ideally planned in advance. 
 

**Dataset Structural Changes**
* There are several proposed or forthcoming changes to the structure of MER Structured Datasets (MSD). They're logged in this issue https://github.com/ICPI/DAQ/issues/17. People can provide feedback/comments on the issue
* Will schedule follow-up meeting to discuss structural changes 
* Code freeze is the 26th  - all changes must be final before then


# April 2, 2018

* Github - https://github.com/ICPI/DAQ - DAQ is using Github as its primary 
  *  Did a quick walk through of Code, Issues, Projects, and Wiki tabs.
  *  All analysts/SMEs and project leads are expected to keep up-to-date with the Github site & new issues. Easy ways of doing this are by either 1) setting notification status to "Watch" so that you’re getting email updates when new issues are posted or 2) following the #DAQ_GIT Channel in Slack
  * Observers/collaborators wouldn't necessarily need to be getting updates as frequently via slack and Github, but should know how to access the Github page so that they can look up info as needed. We recommend that you bookmark the site.
  * DAQ SOW, Planned Activities, Membership & Roles, Release Calendar, Inbrief updates, and notes from biweekly meetings posted on Wiki page of DAQ Github
  * Reach out to Kristy or Abe if you have questions or need help getting started in Github
* DAQ has two Slack channels. Slack is a collaboration & instant messaging platform that ICPI is using. Great way to collaborate across agencies since you can chat in real-time with all your colleagues. Reach out to Kristy or Abe for an invitation if you haven't already joined.
  * #daq channel is for general DAQ conversation, questions, updates to share with the group, etc.
  *  #daq_git channel is integrated with Github site and new issues & comments from Github will show up in this channel 
* Reminder: no sensitive info can be posted on Github or Slack (instead post on sharepoint and include sharepoint link as necessary on Github/Slack). No partner level or site level data (unless anonymized)
### **Workplan Meeting Debrief & Activity Plan Discussion**
* Data Access & Management - this worklane has the most people listed. Historically, this worklane has been focused on releasing Structured Datasets for the people who expressed interest in this worklane. What does that mean to you? What kind of activities are you wanting to be involved in? 
  * People expressed interests in making sure that field teams are comfortable accessing & sub-setting datasets (so cross-over between Access & Field Engagement Work Lanes)
  * Continued involvement in coming up with improvements to SIMS Structured Datasets
  * Need to update training on MER Structured Datasets given the new data element name changes & 5-yr age bands. Anyone interesting in being involved in those training materials should contact Kristy
* Data Quality - anticipating that the Genie DRT will actually get launched this quarter. Once we get the basics up & running we will have a lot of room to expand in this worklane. 
  * Need to liaise with SI Advisor, country teams, HQ/agency counterparts, analytic clusters to prioritize additional data quality checks & go beyond simple data validity checks and move more into the realm of critical programmatic checks (e.g., too much consistency in viral load results; large % change in results this quarter)
  * Long-term goal of moving some data quality checks to a validation report that can be run at the time of data entry
* Integration and Alignment 
  * Let's take a closer look at how the Treatment Cluster is pulling together financial, MER, and SIMS data. See how we can apply approaches to other program areas
  * Let's work with Jeff & others to better understand Outlay data and think through how we can start aligning with MER data. We aren't sure yet, but it's possible that the outlay data may not be broken out by program. So we'll need to think about how to use this data if someone eventually says "it would be interesting to see how Partner X performed on ABC MER indicators…"
  * SIMS - let's think about what useful summary statistics we can pull together for SIMS. Right now there isn't an easy way to determine whether or not there is even enough SIMS data on a particular program area to proceed with meaningful analysis. Imran will open a Github ticket to discuss what kind of summary statistics tables would be useful for integrated analyses. DAQ members encouraged to provide feedback
  * Josh is currently working on pulling together data from the RPM Stoplight Tables that we could potentially update quarterly to look at coverage rates
  * Country teams need a lot of help with data integration & alignment - particularly with external data. Lots of room for engagement/training activities. These are difficult tasks to routinize across all countries though because alignment needs & structures of datasets often vary tremendously between countries - will require lots of one-on-one project work rather than general templates & codes applicable to many OUs
* Field engagement 
  * DAQ needs to develop a menu of specific examples of projects that we can assist country teams with. See Github Issue #10 (https://github.com/ICPI/DAQ/issues/10) & leave comments with specific examples of work that DAQ could assist a country team with. We want to provide concrete examples of specific problems that field staff could approach us for help with


 