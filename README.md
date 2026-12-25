# Tryvia

I’m building Tryvia from the ground up for students and job seekers preparing for exams in Indonesia. **The product is in pre-launch.**

[Try the preview](https://tryvia-beta.vercel.app/) · [Sample question demo (MP4)](./assets/tryvia-demo.mp4)

[![Tryvia’s illustrated exam paths and the option to try a sample question](./assets/tryvia.jpg)](https://tryvia-beta.vercel.app/)

## Let learners try a question first

Is my exam covered? What does practice feel like? I wanted learners to be able to answer both questions before sharing an email address.

I designed the preview around four exam tracks. Each has its own illustrated island. **Coba satu soal** opens a sample exercise without registration. I used JavaScript and CSS for the moving scenery and kept the controls usable when motion is paused.

## When a signup times out

A connection can drop after the server saves a registration but before the browser receives confirmation. Telling someone their request failed would be a guess.

I treat that outcome as uncertain. If the learner tries again, the registration flow checks for an existing entry. Keeping the exercise separate from registration also means a signup problem doesn’t block the sample question.

## What I test

The browser checks the exam choice, email, and consent so learners can correct mistakes immediately. The server enforces the same rules. Keeping both sides in sync is the maintenance cost.

I test invalid requests, missing consent, simulated timeouts, and duplicate submissions. Separate browser checks cover the signup interface.

The silent walkthrough stops at the sample question. The full exam platform is still in development.

---

This showcase covers the public preview. The implementation, original artwork files, and registration data remain private.
