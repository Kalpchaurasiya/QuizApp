QuizApp
A simple DSA Quiz App built with React and Vite.
The app presents randomized multiple-choice questions, tracks answers, includes a timer for each question, and shows results at the end.

-----------------------------------------------------------------------------------------------------------------------------------------------
Features:
  -Randomized (shuffled) quiz questions every time the quiz starts.
  -Timer for each question (20 seconds per question).
  -Option to skip or go to the previous question.
  -Progress bar showing quiz completion.
  -Final results with score and correct/incorrect answers.
  -Simple, responsive UI using React functional components.

--------------------------------------------------------------------------------------------------------------------------------------------------
Installation
 1.Clone the repository
 2.git clone https://github.com/Kalpchaurasiya/QuizApp.git
 3.cd QuizApp
 4.Install dependencies
    npm install
 5.Run the project locally
    npm run dev
 6.Open in browser
 7.The app will run at: http://localhost:5173/

---------------------------------------------------------------------------------------------------------------------------------------------------
Build for Production
  1.npm run build  //This will create a dist/ folder ready for deployment.
  2.Deploy using Vercel, Netlify, or GitHub Pages.

----------------------------------------------------------------------------------------------------------------------------------------------------
Usage:
1.Click Start Quiz to begin.
2.Select an answer for each question.
3.Use Skip to move to the next question without answering.
4.Use Previous to go back to the previous question.
5.On the last question, Next changes to Finish.
6.Final page shows your score and correct answers.

----------------------------------------------------------------------------------------------------------------------------------------------------
Tech Stack:
1.React (Functional Components + Hooks)
2.Vite
3.CSS
4.JavaScript (ES6+)
5.React Hooks Used
 useState → For managing quiz state, answers, current question, timer, and results.
 useEffect → For the timer countdown and handling automatic question progression.

----------------------------------------------------------------------------------------------------------------------------------------------------
Demo:
You can access the live demo here:
https://quiz-app-gamma-five-53.vercel.app
