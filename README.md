# Seva Saathi -- Voice-First Welfare Scheme Guidance

> **Speak → Understand → Check → Get Guidance**

Seva Saathi is a multilingual, voice-first civic assistance prototype
designed to help citizens explore government welfare schemes and
understand the information and documents they may need.

The project focuses on making scheme information easier to access for
people who may find text-heavy portals difficult to use, including
senior citizens, farmers, students, rural residents, and people with
limited digital literacy.

## The Problem

Government welfare information can be difficult to navigate. Citizens
may face:

-   Complex forms and eligibility conditions.
-   Language and literacy barriers.
-   Difficulty identifying schemes relevant to their situation.
-   Limited connectivity or access to digital assistance.
-   Uncertainty about which documents they may need.

## The Solution

Seva Saathi provides a simple interface where a citizen can speak or
type a question, confirm the details understood by the application, and
receive scheme guidance based on the prototype's built-in scheme
information and rule checks.

The current prototype demonstrates a guided citizen workflow rather than
submitting applications to government portals.

## Features

-   **Multilingual interface:** English, Hindi, and Marathi.
-   **Voice input:** Uses the browser's Web Speech API where supported.
-   **Text input:** Citizens can type their question if voice input is
    unavailable.
-   **Guided questions:** Step-by-step fallback for entering age,
    support category, annual income, and residential area.
-   **Review before checking:** Users can review and edit the extracted
    or selected details.
-   **Rule-based scheme matching:** JavaScript rules evaluate the
    entered details against the scheme data included in the project.
-   **Document checklist:** Shows documents associated with a matched
    scheme.
-   **Text-to-speech:** Reads guidance aloud where browser speech
    synthesis is supported.
-   **Printable guidance slip:** Generates a clearly marked mock citizen
    guidance/referral slip that can be printed or saved as PDF.
-   **Privacy controls:** Includes a consent prompt and a control to
    clear the current session's application data.
-   **System & Rules panel:** Makes the prototype's scheme data and
    evaluation process more transparent.

## How It Works

1.  **Listen:** The citizen speaks a question or types it into the input
    field.
2.  **Understand:** The application collects or maps relevant details
    such as age, support category, income range, and rural/urban
    location.
3.  **Confirm:** The citizen reviews and can edit the details before
    proceeding.
4.  **Check:** The application runs its local JavaScript eligibility
    rules against the embedded scheme dataset.
5.  **Guide:** The interface displays the result, relevant document
    checklist, spoken guidance, and an optional mock PDF/printable slip.

**Important design principle:** Eligibility in this prototype is
determined by explicit JavaScript rules, not by an AI chatbot making an
unchecked decision.

## Technology Stack

  -----------------------------------------------------------------------
  Technology                          Purpose
  ----------------------------------- -----------------------------------
  HTML5                               Application structure

  CSS3                                Styling and responsive layout

  JavaScript                          Application flow, language
                                      switching, scheme data, and rule
                                      evaluation

  Tailwind CSS CDN                    Utility-based styling

  Web Speech API                      Browser-supported speech
                                      recognition and speech synthesis

  Font Awesome                        Interface icons

  Browser Print                       Print or save the mock guidance
                                      slip as PDF
  -----------------------------------------------------------------------

## Project Structure

``` text
seva-saathi/
└── index.html       # Main application (HTML, CSS, and JavaScript)
```

## Run Locally

No build step or package installation is required for this single-file
prototype.

1.  Clone the repository:

    ``` bash
    git clone https://github.com/<your-username>/<your-repository>.git
    ```

2.  Open the project folder.

3.  Open `index.html` in a modern browser.

For the best experience with browser microphone features, run the
project through a local development server or a secure HTTPS website.
Microphone access and speech recognition depend on browser support and
permissions.

For example, if Python is installed:

``` bash
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Deploy with GitHub Pages

1.  Push `index.html` to the repository's main branch.
2.  Open the repository on GitHub.
3.  Go to **Settings → Pages**.
4.  Under **Build and deployment**, choose **Deploy from a branch**.
5.  Select the `main` branch and `/ (root)` folder.
6.  Save and wait for GitHub Pages to publish the site.

The published website URL will be shown in the repository's Pages
settings.

## Privacy and Responsible Use

-   The prototype displays a consent notice before the citizen workflow.
-   It is designed not to request or store Aadhaar numbers or government
    ID numbers.
-   The **Delete My Data** control clears the application's current
    session data and displayed inputs.
-   Browser speech recognition may rely on services provided by the
    browser vendor; do not assume voice processing is fully offline.
-   Do not enter sensitive personal information into a demo or
    unverified deployment.
-   The included scheme information and eligibility rules are
    demonstration data. They must be checked against current official
    government notifications and portals before real-world use.

## Limitations

-   This is a prototype, not an official government service.
-   It does not submit applications, verify beneficiaries, or guarantee
    eligibility.
-   Scheme rules and document requirements may change.
-   Voice recognition and text-to-speech availability vary by browser,
    device, language, and internet connection.
-   The interface's offline-ready elements do not mean every browser
    feature, font, icon, or speech service works offline.
-   A mock guidance slip is for information only and is **not** an
    official government document or application receipt.

## Future Improvements

-   Integrate a verified, regularly updated government scheme database
    with source links and last-verified dates.
-   Add robust multilingual speech-to-text and text-to-speech support,
    including offline options.
-   Add carefully designed document scanning and on-device document
    quality checks with explicit user consent.
-   Expand automated tests for every eligibility rule and edge case.
-   Improve accessibility for screen readers, low-vision users, and
    users with limited digital literacy.
-   Add links to official application portals and nearby government help
    centres.

## Contributing

Contributions, issue reports, and suggestions are welcome. Please open
an issue to discuss significant changes before submitting a pull
request. When changing eligibility logic or scheme data, include
reliable official sources and tests for the affected rules.

## Disclaimer

Seva Saathi is an independent educational prototype. It is not
affiliated with, endorsed by, or operated by any government department.
Always confirm scheme eligibility, benefits, and required documents with
the relevant official government source.

------------------------------------------------------------------------

**Built to make civic information easier to understand and access.**





<img width="1906" height="971" alt="image" src="https://github.com/user-attachments/assets/04027f00-9943-4a3b-baa3-24b2ce9b400e" />










