# cowboy-robert-online
Cowboy Robert's Bulls & Cows
A retro western number-deduction game with an AI opponent and real-time online multiplayer

I built a browser version of the classic Bulls and Cows game around Cowboy Robert, a pixel-art cowboy who plays against you, talks back and reacts when you poke him. Players can face Robert or another person online, through random matchmaking or a private room shared by code and password.

AI opponent: Robert narrows the possible numbers after every guess with a constraint-elimination solver, and five moods change how he speaks and reacts.
Online play: a Node.js and Socket.io server handles matchmaking, private rooms, chat, rematches and a 60 second turn timer. Secret numbers stay on the server until the game ends, so a player cannot read the opponent's number from the browser.
Interface: a one-screen-at-a-time flow, day and night themes, touch support for phones, and tools for tracking suspected digits and known positions.
Audio and language: all sound and music is generated in code with the Web Audio API. The standalone version adds eight interface languages and five music styles.

Stack: HTML, CSS, JavaScript, SVG, Web Audio API, Node.js, Express, Socket.io
