# QuizGenius

**An AI-Driven Self-Evaluation Tool to Enhance Independent Learning**  
University of Cebu · CC-RESCOM Group A

A compact, presentation-ready prototype for turning study notes into a self-check quiz and highlighting topics to review. It is a single-page HTML demo built with Bootstrap 5.3 and vanilla JavaScript.

## Run it

Open `index.html` in a browser, or publish the repository with GitHub Pages. No build step, server, or API key is required. Bootstrap is loaded from jsDelivr, so an internet connection is needed for its styles and modal behavior.

## Demo flow

1. Load the sample notes or paste your own, then generate the quiz.
2. Answer the five sample BSIT questions and submit.
3. Review the score, answer explanations, and missed topic tags.
4. Retake only missed questions, then view attempt history or the sample admin panel.

The quiz-generation delay, login/register flow, evaluator list, and API status log are simulated for presentation. Attempts are saved in the browser's local storage. The item-count selector is included in the proposed interface; this compact demo bank contains five questions.

## Figma screen export

Open `figma-export.html` to view all six labeled presentation screens stacked on one page. The screen frames are always visible and can be captured or imported one at a time.
