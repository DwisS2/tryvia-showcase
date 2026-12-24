# Tryvia

An independent exam preparation product I’m building for students and job seekers in Indonesia. **Currently in pre-launch.**

[Explore Tryvia](https://tryvia-beta.vercel.app/) · [Watch the sample question walkthrough](./assets/tryvia-demo.mp4)

[![The Tryvia landing page with a floating island and an option to try one question](./assets/tryvia.jpg)](https://tryvia-beta.vercel.app/)

## Try a question before signing up

A learner arriving at Tryvia has two immediate questions. Does it cover my exam? What will practice feel like?

I built the preview around four floating islands. Each introduces a different path, from university entrance exams to civil service selection. The **Coba satu soal** link takes visitors to a sample question without requiring an email address.

## What I built

- **Interactive artwork.** JavaScript and CSS coordinate the scenery. Visitors can pause motion and still use the page.
- **Practice preview.** A sample question shows the exercise format before a learner requests early access.
- **Early access.** The form and the server endpoint share validation rules for the selected exam, email and consent. Registration tests cover invalid requests and duplicate submissions.

## When a request times out

A learner can lose the connection just after a registration is saved. A generic error encourages them to submit again. I designed the registration flow to distinguish an uncertain result from a confirmed failure and to check for an existing registration on retry.

I keep the exercise and the illustrated navigation separate from the registration endpoint. That lets a visitor explore before sharing any personal information. The cost is keeping the browser and server in agreement about exam choices and consent.

The test suite includes simulated timeouts, retries and invalid consent. Separate browser checks cover the registration interface. For the visual layer, try the question link with motion paused and on a narrow screen.

## What the demo covers

The silent recording moves from the landing screen to the sample exercise. It stops before any registration. The complete exam platform is still in development.

This is a product walkthrough. The implementation, original artwork files and registration data remain private.
