# Thursday, October 9 – Sprint Review

A lot of students struggled with knowing where the homepage of the website is. The main purpose of the web application is for it to work **for students**. Here are the most important feedback points to work on in **Sprint 15**.

## Task Management

For first-year students working individually, each student will focus on **one page**.  
Each squad of **3 students** will have a task management setup so that each student focuses on one page.

There will also be a meeting to discuss whether the sitemap is accurate.  
**Key question:** What is the starting point of the wireflow when opening the app? The client described **three situations**:

### Situations

**1. New user**  
- Starts at the **landing page**, where you sign up for the app.  

**2. Logged in but not in any groups**  
- Starts on the **all groups page**, where you can add new groups.  

**3. Logged in**  
- Starts at the **last group you captured a picture on**.  

You also have different user roles with rights to add/remove users within a group:

- **General user**  signed up as a student  
- **Administrator**  can manage groups, add/remove users  


## Explore

The **explore function** is optional, mainly for desktop.  
The client said the focus should remain on **basic functionality**.  
The database is accurate but URLs need to be handled carefully.


## Design

The design we received is a reference we should follow.  
Do not spend too much time redesigning — just **update the stylesheet** to match the [design requirements](https://github.com/fdnd-agency/snappthis/blob/main/design/SnappthisLayoutTypography.pdf).  
There will be an update to the stylesheet.


# Wednesday, October 29 – Sprint Review

On Wednesday, October 29, we had a **sprint review** with the client.  
Here’s a summary of the feedback received for the upcoming sprint.  

This time, we focused more on components like the **Navigation Bar, Group Overview Page, You Page**, and **SnapMap Overview Page**. Feedback was received as we demonstrated the website to the client.


### Iris – Group Overview Page

- Titles too long — wrap onto a new line instead of using ellipsis  
- Icons are a bit too small  
- Contrast of small text approved  
- Add plus icon yourself or ask the client  
- Back button is not needed  
- Add 0.3 letter spacing to “your groups”  
- Active state is still “to do”  


### Anouk – You Page

- Add dashes between pieces of information  
- Is “other” really needed if you already have “prefer not to say”? → Yes, keep it (now: female, male, prefer not to say, other)  
- Birthdate should be displayed as decades (80s, 00s, etc.)  
- If required options aren’t filled in, an empty state should appear  


### Miel – SnapMap Overview Page

- Mobile should display **at least two columns**  
- Laptop should start with 3/4/5 columns because there’s more space  
- Review the information shown in the list (it’s in different locations)  
- Why is the grid option different from the design? Currently it’s too dominant — follow the design  
- Rounded corners on photos — why? Rounded corners are fine, but we need a study first: test different versions with border-radius and margin  


### General

- **Can you see other people’s profiles?**  
  No, you cannot navigate to another profile. But you **can see the photos they have taken**.  

- **Can a group have multiple SnapMaps open at the same time?**  
  Yes, absolutely. It would be more complete if the SnapMap navigation also highlights the **active user in green**.  

- **Can two SnapMaps in a group have the same name?**  
  No — an error code should appear if that happens.

- Dark mode is currently not a priority.
- Your profile page only ever displays your own pictures.
- Don't use a green background for text that is not interactive.

# Wednesday, November 26 – Sprint Review
- Make the list/grid a smaller menu (make it work on mobile).
- Remove the small grid on mobile? First work it out, then look at it next time.
- Border radius? The emotional value behind the research is good, but make sure to view it in the context of a specific product. We are dealing with a grid in a layout, scrollable and making maximum use of the available space. You don’t want too much empty space. In the design, the photos are placed directly against the edges without margins; keeping white space creates many more lines. So I would prefer not to do that.
- All tags and buttons should have the same border radius.
- Dark mode is a nice idea — if we turn what is light into dark, we’re already a long way there.
- A skeleton screen can also be used on mobile.
- On the home page, when you are logged in, you should land on an active snap map.
- The welcome message is nice, but is it necessary? It’s better to go straight to an active snap map and add the welcome message as a loading state.

# Wednesday, December 17 – Sprint Review
- Do we really need the labels in the header?
- Routing has now been updated.
- The sidebar is fantastic, great that it works responsively.
- Great that the add button only works on mobile.
- On the home page there is now an overview of the most recent snap maps — a nice experiment.
- There could also be an overview showing the most liked or most recent snap maps.
- We are going to combine everything into one.
- Identify what the next group will work on for our handover.
- We asked which parts from the first-year projects they would like to see return, but she didn’t really have an answer.
- Take another good look at the information structure.
- Make sure that liking only works on other people’s photos.
- Go through the MoSCoW method carefully.
- Next meeting: Friday, January 23, 2026, from 10:00 to 11:00.

## Last sprint review 23-01-26

### DATA MODEL
- Convert the current data model into Mermaid
- Send the data model and handover to Marije so she can check before the next group starts

### GENERAL
- Make sure the design is identical across all browsers down to the smallest details → request from Marije to the next team
- Should the login system be handled by Software Development? Marije will discuss this with our lecturers
- The information structure is very complex; if the program paid more attention to this beyond just websites, a web app would be easier to understand in terms of information architecture
- Mobile is intended for creation in groups and desktop is for everyone; more research is needed, not implementation yet
- For the handover, don’t think in pages but more in terms of the data model and other key elements

### HOME
- Change the Snappmap H1 on the home page to “Snappthis”?
- Home should really show the most recently active Snappmap; the app will mainly be reused by existing users rather than new users

### GROUP
- Have the data model reviewed by Marije
- The data model is the core of the handover. It isn’t wrong, but it can be set up in a simpler/more logical way so linking and retrieving data becomes easier. We can explain and document this well for the next group, who can then pass it on to the lecturers so the database can be adjusted.
- Data model → is USER_GROUP needed?

### SNAPPMAP
- Great that you arrive directly at the latest Snappmap via the group page; navigation to other pages will be added in the future via the header dropdown
- The interaction of the add button should be adjusted: the upload button should become the photo button, and the send button should be more clearly indicated as the action to submit → figuring this out would be a great project for a next team
- Great that you can upload photos and take a live photo on mobile and upload it. On desktop you can only choose from files, which is fine since it’s unlikely people will have their desktop screen narrow enough for the button to appear

### SNAPP DETAIL
- Snapp detail page: the date is not clickable, the Snappmap is currently shown twice. The long top bar that now shows the Snappmap should be changed to the group. “Snapp detail” can be removed. Pay attention to the order of the tags; they are currently in the wrong order.
- What happens when you click on the tags? Has this been thought through? Yes, the designs exist, but the pages have not been worked out yet.
- The difference between mobile and desktop behavior when clicking on a location is something that can be addressed later. MOBILE FIRST, because it serves a different function than desktop.

### PROFILE PAGE
- The styling of the profile page should also be consistent across all browsers