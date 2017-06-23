# Goals/questions

Goals | Questions
:----- | :---------
Evaluate the home page | What do people think the site is for?
Evaluate the disclaimer | Do people understand ClinicalTrials.gov is a database and does not endorse studies?
Evaluate the new study summary page | Can people easily find the information they need?
Evaluate search results page | Can people understand the way search results are prioritized?


# Background
The focus of this sprint is to test prototypes and content designed to address high-priority issues uncovered in Sprint 1.  Through these tests, we hope to learn what concepts work well and what we might need to do differently.  This will help us recommend ways to address these issues in our final report. 


# Methods
* 45-60 minute remote interviews and observations (15 minute semi-structured interviews followed by usability testing)
* Sessions recorded via Adobe Connect

# Metrics
Whether participants are able to:
* describe what the site is for, what it means for a study to be listed there, and that there may be risks involved in enrolling
* understand the search results prioritization

# Script
Interview script is available [here](https://docs.google.com/document/d/1BFszPffFzfIL6MAkBRazjklIHMw57Ygl-TdSevAzjhQ/edit#).

# Prototypes
Available [here](https://projects.invisionapp.com/share/R9AVPDEU2#/screens/225847410).

# Results summary

## Participants

* 10 people familiar with ClinicalTrials.gov: 4 in the potential patient/advocate group; 6 in the researcher group. 
* **Note:** Many of these interviews were scheduled weeks in advance. And while the priority this sprint was to talk to patient/advocate users, we carried our interviews with researchers that had been scheduled previously. In 2 cases, we met with patient/advocate users interviewed in the previous sprint. 

## Hypotheses tested
* From the homepage can people understand what the site is for, what they can do here, and what it means for a trial to be listed here? _Closer!_
* Can people understand how search results are prioritized? _Closer!_
* Can people easily find study contact information? _Not quite_
* Where in users' task flow does it makes sense to ask them to confirm their understanding of the risks associated with trial participation, if at all? _Definitely not there yet!_
* What problems are the most severe? _More below_

## Homepage content and interaction

Users commented that the new home page was very clear. We asked people to first look at the legacy site, and the tell us what they though it meant or a study to be listed there. Several people had clear misconceptions when looking at the legacy site which were subsequently cleared up when they looked at the new homepage.  

The new site featured simplified content re: what the site is and task-based navigation to get to the search page.  Most people felt that the task based navigation was very clear in communicating what they could do there, several indicated that the precise text of the button labels could be more clear. 

One of the things we tried was not having search on the landing page, but having it one layer deep in the IA. This felt like a risky approach, as we know that search is user's primary task when coming to the site, but we were trying to balance this user need with the NLM's business need for users to understand what the site is for and what users can find there before diving in. The risk was frustrating users by requiring a click before they could get to search. One user commented on the additional click (quote 1 below), but we did not observe users becoming frustrated. 

- "I assume behind each one of these buttons. It’s bolder and cleaner but you’re making me click an extra time."

 - "Way more simple, very clear why you want to go where you want to go. Find results. It’s funny to use findings as opposed to results. I think CT is results reporting. “Report results” rather than publish findings."

- "I feel like this is the website, 'this is why you’re here.' Tiles to help people go in and find what they’re looking for. "Find open trials" is clear to me"--"Publish findings" i’m unclear about what that would be. Am i to publish findings? ...I don’t know what i would expect to push on that button." 

- "I think this is easier, and there is not a lot of junk. I think you’re on the right path. It is really defined. I really like the 3 buttons." 

 - "The other one [the ClinicalTrials.gov beta site], you don’t know what you're jumping into, there is this box here [in our mockup] that says, search for trials to participate in. When we searched before, it took me to a bajillion things, this seems less complicated."

  - "The [homepage on the] current site, you’re searching, but you’re not sure what you’re searching for, and you have to click on something here. It [our mockup] seems more intuitive in the way people would want to use the site.”



## Search 

In our previous research, we learned that people want a simple search box where they can enter anything "like Google", but that they also want to be able to search for a particular disease or condition by location. Our new search featured two search boxes, one for a keyword and another for location. This was generally well-received. One interview mentioned that their needs as an investigator were not met by the search functionality in our mockup, which did not include advanced search. How we would execute advanced search in v2.0 needs to be designed.

- "One thing it does in the first box, it makes it welcoming to someone who might be a patient and needs to be on a trial, as opposed to the beta site."

- "Visually i like it. Umm. to me it feels significantly different, it feels fresher and cleaner. I like that the keyword is so prominent, location, that’s a key thing for people."
 
- "I can’t find advanced search. I search by NCT or author. I’m an investigator, so I need different search than a patient."
 

## Search results

In our previous round of research we learned that users were confused about search results and often made incorrect assumptions about why particular studies were included in their results and how results were ordered. We also learned that many users visit the site frequently to run the same searches looking for new studies. 

We tried a few things to help people understand search and search results. We added:
- a dropdown showing that results were ordered by relevance
- an indication of what studies are "new" 
- for user who selected the "find a trial to participate in" button, we defaulted to showing only "recruiting" studies with a check box. 

Adding the relevance label appeared to resolve the confusion about how results were ordered, and users generally liked that we defaulted to showing only recruiting studies. Several people commented that being able to see what is new would help them. 

- "I see that it says foremost, I see it says it’s sorted by most relevant. I’m assuming it is showing based on what it found, the subject PTSD and the location. I do see that it was clicked filtered by recruiting. So you're no longer seeing all the ones there, you see the ones that are recruiting to start."

However, users still commented that exactly what makes a search result "relevant" remains unclear. 


## Contact information on the study summary page
We learned in previous research that easy access to study coordinator contact information is a critical need. We tried putting a button to contact the study coordinator at the top of the page and added side navigation that included "contact information." Many users missed these and immediately began scrolling up and down the study record, eventually locating contact information with relative difficulty.  

We hypothesize that when people are looking for contact information, they are looking for something that looks like an address block or phone number. An idea we would like to test is replacing the contact information button with the actual phone number and address to see if it better meets users expectations re: what they are actually looking for. We will need to address how this would be implemented for studies that have multiple locations and contacts. 


## Understanding the risks
In our previous research, helping users understand that these trials are not necessarily endorsed or safe and that there may be risks associated with participation was a critical need. The homepage features a disclaimer, but we also learned that many users get to a study record through Google search, bypassing the homepage. We prototyped 2 ideas to help users understand the risks associate with trial participation. Both featured disclaimer text on the study record detail page in a pink shaded box with information about who to contact, but they differed in the exact test of the disclaimer and how the contact information was presented: **Option 1** had the existing disclaimer text and showed the contact information in the pink shaded box, and **Option 2** had a more plain language disclaimer, and hid the contact information behind a link labeled "I understand the risks, show contact information."

**Option 1**  Users commented that they would be less likely to read the more formal language in this option, as it sounded like legalese and something they would not understand anyway. 

- "I think the simpler the better. I don't know, I’m not a lawyer. Do it however you want. It’s a little off-putting."

- "Between the two, personally, the second one just seems more friendly and I’m able to automatically know “oh, hey you should probably do that!” I’m not as inclined to think “what the heck does that mean?” It’s very clear. I would more likely pay to attention to the second one."


**Option 2**   Users commented that they would be more likely to read the plainer language disclaimer text, but several commented that hiding the contact information and asking folks to confirm that they "understand the risks" was not helpful. The reasons we heard are that users expect to encounter warning information earlier in their flow (they should already have an idea of the risks of trial participation before they get to the point of wanting to contact someone), However, we also learned that there is an important distinction between the risks of enrolling in any trial vs. the an individual's risk of participating in a specific trial. We found that our disclaimer was geared toward people understanding that trials are not vetted and therefore risky, but was interpreted as being about an individuals' personal risk of participating, which they likely cannot know without talking to a healthcare professional. 


- “It looked pretty lawyerly to me, and I’m not sure you want to go in that direction. It seems to me you want to be informational. The notion of risk, in general, should be about the information. Risk at the level of the interventional study will be a different part of the informed consent. I would be loath to put qualifiers and barriers to just providing information.”

- “You might want people to read through before getting to contact, but the more I think about that, the contact information is really important, so making that really easy to find is the better approach until you find that it leads to less useful contacts."

- "I’m not a bioethicist, but I don’t know if I have to understand the risks to get contact information.”

- "Well, if i wanted to, i feel like i don’t want to click that because i don’t know what risks you’re trying to get me to understand. Well i don’t know anything about this study. The wording bothers me. I know what i would do…"

We asked folks where they would expect to find this information, and they told us they would expect to have encountered it or understood it before they got to the point of wanting to contact someone about a particular trial: 

-  "Right at the beginning, [something like] portal for patients and families enroll in a trial. I’d almost pose [the pink shaded] box as a question, I’d have it somewhere in the beginning before you enroll. I’d almost have it in the bar at the top of the ct.gov beta. 'I’d say interested in enrolling in a study?' I’d almost have it up there before you enroll in a study."

 - "I would rather just have it “I understand… always show…” Because you already know that going in. [you already know that there are risks]



