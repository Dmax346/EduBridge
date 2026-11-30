# EduBridge
EduBridge is a p5.js app that helps students find learning resources, study tools, and peer support, with favorites saved in the browser.

// ============================================================
// VARIABLES
// ===============================================================

// Stores all of the buttons on the home screen
let buttons = [];

// Controls which screen is currently displayed
let currentScreen = "home";

// Remembers the screen the user came from so the back button works
let previousScreen = "home";

// Stores the card the user selected
let selectedCard = null;

// Stores the cards currently being displayed
let currentCards = [];

// Stores the clickable areas of cards
// This allows the program to determine which card the user clicked
let itemAreas = [];

// Controls how far the card pages have been scrolled
let scrollOffset = 0;


// =============================================================
// SETUP
// ============================================================

// setup() runs once when the program starts
function setup() {

  // Creates a 380 x 590 pixel canvas, designed like a phone screen
  createCanvas(380, 590);

  // Creates the buttons for the home screen.
  // Each button stores:
  // label = text displayed on the button
  // y = vertical position
  // screen = screen to open when clicked
  buttons = [
    {label:"Find Resources",y:200,screen:"resources"},
    {label:"Study Tools",y:255,screen:"study"},
    {label:"Community Help",y:310,screen:"community"},
    {label:"My Saved Tools",y:365,screen:"saved"},
    {label:"Sources & Info",y:420,screen:"sources"},
    {label:"Why EduBridge?",y:475,screen:"why"}
  ];
}


// ============================================================
// MAIN DRAW FUNCTION
// ==============================================================

// It redraws the app and determines which screen should appear.
function draw() {

  // Draws the light gradient background
  drawGradientBackground();

  // currentScreen controls which part of the app is displayed.
  // This is the main navigation/save system of EduBridge.

  if (currentScreen === "home") drawHome();

  else if (currentScreen === "resources")
    drawCardPage(
      "Resources",
      "Recommended for You",
      getResourceCards()
    );

  else if (currentScreen === "study")
    drawCardPage(
      "Study Tools",
      "Tools to Help You Learn",
      getStudyCards()
    );

  else if (currentScreen === "community")
    drawCardPage(
      "Community Help",
      "Connect & Get Support",
      getCommunityCards()
    );

  else if (currentScreen === "saved")
    drawCardPage(
      "Saved Tools",
      "Your Favorited Resources",
      getSavedCards()
    );

  else if (currentScreen === "detail")
    drawDetail();

  else if (currentScreen === "sources")
    drawSources();

  else if (currentScreen === "why")
    drawWhyEduBridge();
}


// =============================================================
// BACKGROUND
// ============================================================

// Creates the gradient background and moving decorative circles
function drawGradientBackground() {

  // Draws one horizontal line for every row of the canvas
  // to create a smooth color gradient.
  for (let i=0;i<height;i++) {

    // Gradually changes from light blue to almost white from top to bottom
    let c=lerpColor(
      color(220,235,255),
      color(245,248,255),
      i/height
    );

    stroke(c);
    line(0,i,width,i);
  }

  // Adds subtle moving circles for decoration
  noStroke();
  fill(70,130,255,100);

  ellipse((frameCount*.5)%width,100,80);
  ellipse((frameCount*.3)%width,300,120);
}


// ============================================================
// HOME SCREEN
// ===============================================================

// Draws the main EduBridge home screen
function drawHome() {

  textAlign(CENTER);

  // Main title
  fill(30,60,120);
  textSize(38);
  text("EduBridge",width/2,70);

  // App subtitle
  fill("black");
  textSize(16);
  text("Bridging the gap in education",width/2,105);

  // Creator information
  textSize(16);
  text("By: Dylan M. Portillo",width/2,130);

  // Question above the navigation buttons
  textSize(16);
  text("What were you looking for today?",width/2,175);

  // Draws all six navigation buttons
  drawButtons();
}


// =============================================================
// HOME BUTTONS
// ============================================================

// Draws every button stored in the buttons array
function drawButtons() {

  // Loops through every button object
  for (let b of buttons) {

    // Checks whether the mouse is currently over the button
    let hover =
      mouseX>40 &&
      mouseX<340 &&
      mouseY>b.y &&
      mouseY<b.y+45;

    // Draws a subtle shadow behind the button
    fill(0,0,0,30);
    rect(43,b.y+3,300,45,15);

    // Changes the button color when the user hovers over it
    fill(
      hover
        ? color(90,150,255)
        : color(70,130,255)
    );

    rect(40,b.y,300,45,15);

    // Draws the button's label
    fill(255);
    textSize(15);
    textAlign(CENTER,CENTER);
    text(b.label,width/2,b.y+22);
  }
}


// ============================================================
// CARD PAGES
// ============================================================

// This function is reused for Resources, Study Tools,
// Community Help, and Saved Tools.
//
// Instead of creating four separate page-drawing functions,
// one function can display different information depending
// on the data it receives.
function drawCardPage(title,subtitle,cards) {

  // Calculates the total amount of space needed
  // based on the number of cards.
  let totalHeight=150+cards.length*100;

  // Determines whether the page needs scrolling
  let scrolling=totalHeight>height;

  // ----------------------------------------------------------
  // SCROLLING
  // ----------------------------------------------------------

  if (scrolling) {

    // If the mouse is near the bottom, move the screen upward
    if (mouseY>height-100&&mouseX>20&&mouseX<width-20)
      scrollOffset=lerp(
        scrollOffset,
        height-totalHeight-30,
        .05
      );

    // If the mouse is near the top, move the screen back down
    else if (mouseY<180)
      scrollOffset=lerp(scrollOffset,0,.05);

  } else {

    // If scrolling is unnecessary, keep the page in its
    // normal position
    scrollOffset=0;
  }

  push();

  // Moves all of the cards according to scrollOffset
  translate(0,scrollOffset);

  // Stores the currently displayed cards
  currentCards=cards;

  // If there are no saved cards, display a message
  if (!cards.length) {

    fill('black');
    textAlign(CENTER,CENTER);
    textSize(17);

    text(
      "No resources saved yet.\nTap the star icon on any resource to save it.",
      width/2,
      height/2-scrollOffset
    );

  } else {

    // Draw all of the cards
    drawCardList(cards);
  }

  pop();

  // Draw the page header
  drawTopBar(title);

  // Draw the subtitle area
  noStroke();
  fill(240,246,255);
  rect(0,100,width,45);

  fill(50);
  textAlign(LEFT,TOP);
  textSize(16);
  text(subtitle,25,115);

  // Display a scrolling instruction when scrolling is possible
  if (scrolling) {

    let alpha=map(
      sin(frameCount*.05),
      -1,
      1,
      130,
      230
    );

    fill(245,248,255,220);
    rect(0,height-30,width,30);

    fill(30,60,120,alpha);
    textAlign(CENTER,CENTER);
    textSize(11);

    text(
      "Move mouse to top or bottom of the page to scroll ↕",
      width/2,
      height-15
    );
  }
}


// ============================================================
// DATA BELOW:
// ============================================================

// Combines Resources, Study Tools, and Community Help
// into one large array.
function getAllCards() {

  // The spread operator takes the contents of each
  // array and combines them into one array.
  return [
    ...getResourceCards(),
    ...getStudyCards(),
    ...getCommunityCards()
  ];
}


// ------------------------------------------------------------
// RESOURCE DATA
// ------------------------------------------------------------

function getResourceCards() {

  return [

    // Each object represents one resource.
    // title = name of the resource
    // desc = description
    // link = website opened when selected

    {
      title:"Free Tutoring",
      desc:"Homework help with KhanAcademy",
      link:"https://khanacademy.org"
    },

    {
      title:"Study Guides",
      desc:"Flashcards and study tools with Cram",
      link:"https://cram.com"
    },

    {
      title:"Scholarships",
      desc:"Find college funding with FastWeb",
      link:"https://fastweb.com"
    }
  ];
}


// ------------------------------------------------------------
// STUDY TOOL DATA
// ------------------------------------------------------------

function getStudyCards() {

  return [
    {
      title:"Flashcards",
      desc:"Memorize terms with Quizlet",
      link:"https://quizlet.com"
    },

    {
      title:"Practice Quiz",
      desc:"Test yourself with Kahoot!",
      link:"https://kahoot.com"
    },

    {
      title:"Step Help",
      desc:"Solve problems with help from WolframAlpha",
      link:"https://wolframalpha.com"
    }
  ];
}


// ------------------------------------------------------------
// COMMUNITY DATA
// ------------------------------------------------------------

function getCommunityCards() {

  return [
    {
      title:"Ask a Question",
      desc:"Student help on Chegg",
      link:"https://chegg.com"
    },

    {
      title:"Peer Support",
      desc:"Talk to students with TalkCampus",
      link:"https://talkcampus.com"
    },

    {
      title:"Mentor Help",
      desc:"Guidance from mentors with Schoolhouse",
      link:"https://schoolhouse.world"
    }
  ];
}


// ============================================================
// SAVED CARDS
// ============================================================

// Returns only the cards that the user has favorited.
function getSavedCards() {

  // filter() checks every card and keeps only cards
  // whose favorite value is "true".
  return getAllCards().filter(
    card =>
      localStorage.getItem("fav_"+card.title)==="true"
  );
}


// ============================================================
// CARD LIST
// ============================================================

// Draws all of the cards on a page
function drawCardList(items) {

  // Clears the old clickable areas before creating new ones
  itemAreas=[];

  // Starting vertical position of the first card
  let y=160;

  // Loop through every card
  for (let i=0;i<items.length;i++) {

    // Draw the card
    drawCard(
      25,
      y,
      330,
      80,
      items[i],
      i
    );

    // Move down 100 pixels before drawing the next card
    y+=100;
  }
}


// ============================================================
// INDIVIDUAL CARD
// ============================================================

// Draws one resource card
function drawCard(x,y,w,h,item,index) {

  // Checks whether the mouse is over the main part of the card
  let hoverCard =
    mouseX>x &&
    mouseX<x+w-45 &&
    mouseY>y+scrollOffset &&
    mouseY<y+scrollOffset+h;

  // Checks whether this card has been saved
  let fav =
    localStorage.getItem("fav_"+item.title)==="true";

  // Card shadow
  fill(0,0,0,25);
  rect(x+4,y+4,w,h,15);

  // Main card
  fill(
    hoverCard
      ? color(235,240,255)
      : 255
  );

  rect(x,y,w,h,15);

  // Card title
  fill(30,60,120);
  textSize(16);
  textAlign(LEFT,TOP);
  text(item.title,x+15,y+15);

  // Card description
  fill('black');
  textSize(15);
  text(item.desc,x+15,y+45);

  // ----------------------------------------------------------
  // FAVORITE STAR
  // ----------------------------------------------------------

  let starX=x+w-30;
  let starY=y+25;

  // Checks whether the mouse is hovering over the star
  let hoverStar =
    dist(
      mouseX,
      mouseY,
      starX+5,
      starY+5+scrollOffset
    )<20;

  textSize(22);
  textAlign(CENTER,CENTER);

  // Saved cards show a filled star.
  // Unsaved cards show an empty star.
  fill(
    fav
      ? color(255,200,0)
      : (hoverStar ? 120 : 200)
  );

  text(
    fav ? "★" : "☆",
    starX,
    starY
  );

  // Save the card's location so mousePressed()
  // knows where the card can be clicked.
  itemAreas[index]={
    x,
    y,
    w,
    h,
    item
  };
}


// ============================================================
// DETAIL PAGE
// ============================================================

// Displays information about the card selected by the user
function drawDetail() {

  // Use the selected card's title as the page title
  drawTopBar(selectedCard.title);

  // Display the card's description
  fill(60);
  textAlign(CENTER,TOP);
  textSize(15);

  text(
    selectedCard.desc,
    40,
    160,
    300,
    100
  );

  // Display the button that opens the resource
  drawOpenButton();
}


// ------------------------------------------------------------
// OPEN RESOURCE BUTTON
// ------------------------------------------------------------

function drawOpenButton() {

  // Detects whether the mouse is hovering over the button
  let hover =
    mouseX>90 &&
    mouseX<290 &&
    mouseY>300 &&
    mouseY<350;

  // Button shadow
  fill(0,0,0,30);
  rect(93,303,200,50,15);

  // Button
  fill(
    hover
      ? color(90,150,255)
      : color(70,130,255)
  );

  rect(90,300,200,50,15);

  // Button text
  fill(255);
  textAlign(CENTER,CENTER);
  textSize(16);
  text("Open Resource",190,325);
}


// ============================================================
// SOURCES PAGE
// ============================================================

function drawSources() {

  // Draw the standard top navigation bar
  drawTopBar("Sources & Info");

  // Draw the information and sources
  drawInfoText();
}


// Displays information about EduBridge and its sources
function drawInfoText() {

  // ----------------------------------------------------------
  // ABOUT EDUBRIDGE
  // ----------------------------------------------------------

  fill(30,60,120);
  textSize(23);
  textAlign(CENTER,TOP);

  text(
    "About EduBridge:",
    width/2,
    120
  );

  let info =
    "EduBridge is an educational support app designed to help close gaps in learning access by connecting students to free resources, study tools, and peer support.\n\n"+
    "The app provides organized pathways to tutoring, scholarships, and guided learning materials in one place.";

  fill('black');
  textSize(15);

  text(
    info,
    40,
    180,
    300,
    220
  );

  // ----------------------------------------------------------
  // SOURCES
  // ----------------------------------------------------------

  fill(30,60,120);
  textSize(23);

  text(
    "Sources:",
    width/2,
    340
  );

  let sources =
    "KhanAcademy (khanacademy.org)\n"+
    "Cram (cram.com)\n"+
    "FastWeb (fastweb.com)\n"+
    "Quizlet (quizlet.com)\n"+
    "Kahoot! (kahoot.com)\n"+
    "WolframAlpha (wolframalpha.com)\n"+
    "Chegg (chegg.com)\n"+
    "TalkCampus (talkcampus.com)\n"+
    "Schoolhouse (schoolhouse.world)";

  fill(70);
  textSize(14);

  text(
    sources,
    40,
    400,
    300,
    180
  );
}


// ============================================================
// WHY EDUBRIDGE?
// ============================================================

// Explains the problem EduBridge is designed to address
function drawWhyEduBridge() {

  drawTopBar("Why EduBridge?");

  // ----------------------------------------------------------
  // THE PROBLEM
  // ----------------------------------------------------------

  fill(30,60,120);
  textAlign(CENTER,TOP);
  textSize(18);

  text(
    "THE EDUCATIONAL ACCESS GAP",
    width/2,
    120
  );

  // Main statistic
  fill(70,130,255);
  textSize(50);

  text(
    "40%",
    width/2,
    150
  );

  // Explanation of the statistic
  fill('black');
  textSize(15);

  text(
    "of public-school students were estimated to have started the 2024–25 school year behind grade level in at least one subject.",
    35,
    215,
    310,
    100
  );

  // ----------------------------------------------------------
  // WHY IT MATTERS
  // ----------------------------------------------------------

  fill(30,60,120);
  textSize(18);

  text(
    "WHY THIS MATTERS:",
    width/2,
    280
  );

  fill('black');
  textSize(15);

  text(
    "Students do not always have equal access to tutoring, study materials, scholarships, or academic guidance. Finding the right support can be a barrier on its own.",
    35,
    315,
    310,
    90
  );

  // ----------------------------------------------------------
  // EDUBRIDGE'S GOAL
  // ----------------------------------------------------------

  fill(30,60,120);
  textSize(18);

  text(
    "EDUBRIDGE'S GOAL:",
    width/2,
    415
  );

  fill('black');
  textSize(15);

  text(
    "EduBridge aims to make academic support more accessible" +
    " so students can focus less on finding help and more on learning.",
    35,
    455,
    310,
    50
  );

  // Source of the statistic
  fill('black');
  textSize(14);

  text(
    "Source: National Center for Education Statistics \n"+
    "2024–25 School Pulse Panel",
    width/2,
    505
  );
}


// ============================================================
// TOP NAVIGATION BAR/ HEADER
// ============================================================

// Creates the blue header used on all non-home screens
function drawTopBar(title) {

  fill(70,130,255);
  rect(0,0,width,100);

  // Displays the current page title
  fill(255);
  textAlign(CENTER,CENTER);
  textSize(24);

  text(
    title,
    width/2,
    50
  );

  // Adds the back button
  drawBackButton();
}


// ============================================================
// BACK BUTTON
// ============================================================

function drawBackButton() {

  // Detects whether the mouse is hovering over the back button
  let hover =
    mouseX>15 &&
    mouseX<65 &&
    mouseY>35 &&
    mouseY<65;

  // Button
  fill(255,255,255,hover?230:180);
  rect(15,35,50,30,10);

  // Arrow
  fill('black');
  textSize(35);
  textAlign(CENTER,CENTER);

  text(
    "←",
    40,
    48
  );
}


// ============================================================
// USER INTERACTION
// ============================================================

// mousePressed() runs whenever the user clicks the canvas.
//
// This function is responsible for navigation, opening cards,
// saving resources, and opening external websites.
function mousePressed() {


  // ==========================================================
  // HOME NAVIGATION
  // ==========================================================

  if (currentScreen==="home") {

    // Check every button
    for (let b of buttons) {

      // Check whether the click occurred inside the button
      if (
        mouseX>40 &&
        mouseX<340 &&
        mouseY>b.y &&
        mouseY<b.y+45
      ) {

        // Remember that the user came from the home page
        previousScreen="home";

        // Change the current screen to the button's destination
        currentScreen=b.screen;

        // Reset scrolling
        scrollOffset=0;

        return;
      }
    }

    return;
  }


  // ==========================================================
  // BACK NAVIGATION
  // ==========================================================

  // Checks whether the back button was clicked
  if (
    mouseX>15 &&
    mouseX<65 &&
    mouseY>35 &&
    mouseY<65
  ) {

    // Return to the previous screen
    currentScreen=previousScreen;

    // Reset the previous screen
    previousScreen="home";

    // Reset scrolling
    scrollOffset=0;

    return;
  }


  // ==========================================================
  // OPEN RESOURCE
  // ==========================================================

  if (currentScreen==="detail") {

    // Check whether the Open Resource button was clicked
    if (
      mouseX>90 &&
      mouseX<290 &&
      mouseY>300 &&
      mouseY<350
    )

      // Open the selected resource's website
      if (selectedCard.link)
        window.open(selectedCard.link);

    return;
  }


  // ==========================================================
  // CARD INTERACTION
  // ==========================================================

  // Only perform card interaction on card-based screens
  if (
    ["resources","study","community","saved"]
      .includes(currentScreen)
  ) {

    // Ignore clicks in the top navigation area
    if (mouseY<150) return;

    // Check every clickable card
    for (let a of itemAreas) {

      // Adjust the card's position based on scrolling
      let adjustedY=a.y+scrollOffset;

      // Check whether the user clicked inside this card
      if (
        mouseX>a.x &&
        mouseX<a.x+a.w &&
        mouseY>adjustedY &&
        mouseY<adjustedY+a.h
      ) {


        // ====================================================
        // FAVORITE / SAVE
        // ====================================================

        // If the click is near the right side of the card,
        // treat it as a click on the star.
        if (mouseX>a.x+a.w-45) {

          // Check whether the card is already saved
          let fav =
            localStorage.getItem(
              "fav_"+a.item.title
            )==="true";

          // Toggle the saved state.
          // true becomes false, and false becomes true.
          localStorage.setItem(
            "fav_"+a.item.title,
            !fav
          );

          return;
        }


        // ======================================================
        // DETAIL PAGE
        // ====================================================

        // Store the card the user selected
        selectedCard=a.item;

        // Remember which page the user came from
        previousScreen=currentScreen;

        // Open the detail page
        currentScreen="detail";

        return;
      }
    }
  }
}
