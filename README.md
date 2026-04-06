# T1dpal-v1-my-cs50-final-project
Video Demo: https://youtu.be/FhOrEr6j2dk
Description:

T1dpal – Tool to Help People with Type 1 Diabetes Manage Insulin

T1dpal is a tool I built to help people with Type 1 diabetes manage their insulin when using pens. I wanted to make something that makes it easier to keep track of insulin, calculate the right doses based on carbohydrates, and check how many carbs are in meals using AI. I made this app using Python, Kivy for the interface, and Flask for the back-end. The app stores all the data in an SQLite3 database, which keeps track of the user’s insulin doses and other information.

The project has four main parts: Main Page, Add Dose, Calculator, Carbs Calculator

The Main Page shows the user’s Insulin on Board (IOB), which means the insulin that is still active in the body. This is really useful because it helps prevent taking too much insulin at once. I tried to make the page simple so users can quickly see how much insulin is already working in their body. At first, I had to figure out how to show this information clearly using the database, which was a little tricky, but it worked out in the end.

The Add Dose page lets users enter insulin doses for every hour. You can add a new dose, edit one you made before, or delete it if needed. All the data is saved in the database, which is important because the calculator uses this information to give better results. This part of the app was fun to build because it felt like creating a real tool that people could actually use every day.

The Calculator page helps users figure out how much insulin they should take based on the carbs they eat. It looks at the database and the timing of previous doses to calculate the correct amount. One problem I ran into was formatting the insulin data from the database so it could be used with timestamps. I didn’t expect this to be so tricky, but after some trial and error, I got it working. It was really satisfying when the calculations finally started giving the right numbers.

The Carbs Calculator uses AI, specifically LLaVA:13B, to estimate carbohydrates in food. Users just take a photo of their meal, and the AI gives the number of carbs. I made it show only numbers to keep it simple and avoid unnecessary text. Connecting the AI to the app was the hardest part for me. At first, I had no idea how to make it work, but I experimented a lot and finally figured out a way to make it smooth and reliable. Seeing it work correctly for the first time was a great feeling.

While building T1dpal, I learned a lot about designing apps in Kivy, working with databases, and using AI in real applications. I also learned how to make AI outputs more useful for users. The most challenging part was connecting everything together, especially the AI, in a way that felt natural inside the app.

The app does not require users to log in, which makes it very easy to use. All the data is stored locally in the database. The app focuses only on insulin management and carb calculation, keeping it simple and fast. I wanted users to be able to open it and immediately get the information they need without any extra steps.

I had a lot of fun making T1dpal. It was a big challenge, but I learned so many new skills. In the future, I want to improve the look of the app, make it easier to use, and maybe even release it on app stores so more people can benefit from it. My goal is to make a tool that really helps people with Type 1 diabetes manage their health safely and easily.

In short, T1dpal combines Python, Kivy, SQLite3, and AI to create a helpful tool for diabetes management. It shows insulin on board, calculates doses, and estimates carbs in meals. Building this project was a great learning experience, and it can keep growing with new features and improvements. I’m excited to continue working on it and make it even more useful for users in the future.
