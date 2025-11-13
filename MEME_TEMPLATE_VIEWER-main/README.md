Step 1: Creating the React Project

I started by setting up a new React project using the standard create-react-app setup.
Once it was ready, I opened it in VS Code. This gave me the basic folder structure — including src, App.jsx, and index.css — where I planned to build and style all the components later.

Step 2: Setting Up Tailwind CSS

The next step was to add Tailwind CSS.
I installed the required dependencies and updated the configuration file so that it scans all React files for Tailwind classes.
Then, I added the Tailwind directives in the main CSS file.
After that, I could easily style everything using Tailwind’s utility classes instead of writing long custom CSS. It made the process much quicker and cleaner.

Step 3: Organizing the Project

Once Tailwind was working, I organized the folder structure.
I created a components folder for reusable UI elements (like Navbar, Search Bar, and Meme Card) and a pages folder for the main screens (like the Home page).
This setup made the project neat and easier to manage later.

Step 4: Building the Navbar

I began with the Navbar component.
It simply showed the app’s title — “Meme Dashboard” — in bold, centered text.
I gave it a white background and a slight shadow to separate it from the content below.
This Navbar stayed visible on every page for a consistent layout.

Step 5: Adding the Search Bar

Next, I created the SearchBar component.
It was a simple input field placed just below the Navbar.
At first, it was a bit narrow, but later I adjusted it so that its width matched perfectly with the meme grid below (just like in the reference video).
It let users search memes instantly as they typed.

Step 6: Designing the Meme Card

Then I worked on the Card component, which displayed each meme.
Every card included:

The meme image

Its title or name

Step 7: Creating the Meme Grid

After that, I built the MemeGrid component.
It displayed all meme cards in a responsive grid layout.
Using Tailwind’s grid utilities, the layout automatically adjusted — for example, two columns on small screens, three or four on larger ones.
No extra CSS was needed, which made it super simple.

Step 8: Making the DashBoard Page

I then created a Home page inside the pages folder.
This page handled everything — fetching memes from the API, storing them in React state, filtering them based on the search input, and displaying both the search bar and meme grid together.
The layout was centered and well-aligned so everything looked balanced.

Step 9: Connecting All Components

Once all the components were ready, I imported them into the App component.
When the app loaded, it displayed the Navbar on top and the Home page (with the search bar and meme grid) right below it — everything connected smoothly.

Step 10: Fetching Data from the API

Inside the Home page, I used the public ImgFlip Meme API to get real meme data.
When the app loaded, it fetched the list of memes and stored them in state.
Then, as users typed in the search box, the memes filtered automatically — giving instant results.

Step 11: Testing and Adjusting

After connecting everything, I ran the app to check how it looked and worked.
I compared it with the YouTube reference video and made small adjustments to spacing, padding, and grid layout until the UI matched perfectly.
I also made sure the search bar and meme grid were exactly the same width.

Step 12: Final Touches and Responsiveness

Finally, I polished the design using Tailwind.
I made sure the layout looked clean on all screen sizes, the hover effects worked properly, and everything stayed centered.
The best part — the entire UI was built only with Tailwind CSS, without using any external UI libraries.

Step 13: Running the Final App

Once everything looked good, I ran the app locally for a final test.
The memes loaded correctly, the search worked in real-time, and the design looked neat and responsive.
That’s when I considered the project complete.