# Setup Instructions

1. Install Node and nvm (https://github.com/nvm-sh/nvm).
2. Run `nvm install` and `nvm use` in the base directory.
3. Run `npm install` and `npm run dev` to test locally.
4. When changes are good, run `npm run build` to double check that there are no build errors.


# Adding more patients
Add more patients in `data/patients.json`.

# Modifying prompts
`src/lib/buildPatientSystemPrompt.ts` and `src/app/api/grade/route.ts` store the patient and grading prompts respectively.
# pertinent-gpt
