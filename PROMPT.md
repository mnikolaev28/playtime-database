# Claude Prompt

Put photos of your two sketches in the `sketches` folder first. Then copy everything below the line into the Claude Code panel in VS Code and fill in every [bracket]. Type `@` to point Claude to a file.

---

I'm an interaction design student.
My hand-drawn sketches of a homepage and detail page are @sketches/[homepage photo] and @sketches/[detail page photo]. They're for a website that archives 41 observations of play at Northeastern University. Please replace @index.html with my website, built as a working web page, and keep all the code in that one file. Don't change anything in the data or photos folders.

**The Data**
All 41 entries the site must include are in @data/play-time-database.csv. Use only this data. Don't invent entries, fields, or details. Every entry must appear on the homepage. Show each entry's photo using the path in its photo column, for example photos/row-02.jpg. Row 26 also has a video in its video column, and row 17 has no photo.

**My Sketches: Homepage**
I organized the homepage primarily by the emotion elicited by each play entry, combined with the "pull" for playing in each entry, plotted based on individual vs. collective play. The idea is that there are circle groups plotted horizontally on a scrollable x-axis, based on the people involved: if there is two entries which evoke the same emotion but one is individually vs. communally, theey should each be located in two different circles of the same color. The pull to play is represented by the shape of the box containing the entries. And if there are circles near each other where the same pull to play was noted but had different results emotionally, the circles should overlap like shown in the sketch. @Untitled_Artwork 15.png @Untitled_Artwork 16.png @Untitled_Artwork 17.png

- Please include my definition: “Play is a state of being that people engage in for the sole purpose of the experience and the emotions it evokes, rather than the end result. 
Play at Northeastern grows as a voluntary, instinctual choice to explore and interact with our surroundings. It can be an individual or shared experience, initiated by desire, curiosity, challenge, instant gratification, chance, collection, urgency and visibility. And it results in positive feelings of joy, delight, contentment, curiosity, humor, or focus.”

- Colors: red #EF476F = Humor, blue #118AB2 = focus/contentment, green #06D6A0 = wonder, purple #8178BA = curiosity, yellow #FFD166 = joy/delight.
- Typefaces: Albert Sans 
- Size or position means: Size of circle categories should fit the number of entries inside
- What you can tap/click: clicking on a circle category will zoom a user into that cricle to see the different entries contained clearer. Each entry in this wider view will contain the picture, title and a brief description. Each entry will be clickable, and clicking on it will pop up the full card of that events details, which a user can exit by clicking outside the card. 

**My Sketches: Detail page**
When someone clicks an entry, show a detail page with: title, date, place, description, emotion evoked, pull to play, play strategy used, individual vs. collective play, and the Insight quote. A user can exit by clicking outside the card, but also include an exit X button option just in case. 

**Design**
Don't design it for me.
Match the layout of my sketches as closely as you can.
Default colors to black, white, and gray unless I indicate otherwise.
Make it mobile friendly: the layout should work on a phone screen, with text readable without zooming and tap targets big enough for a finger.
Don't add hover effects or tooltips. Everything should work by tapping or clicking, and nothing should be hidden behind a hover.
Follow usability and accessibility best practices.
If something in my sketches is unclear, tell me what you assumed instead of guessing silently.
