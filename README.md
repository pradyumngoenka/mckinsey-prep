# mckinsey-prep

A practice hub for McKinsey's Junior Delivery Consultant (Growth Marketing and Sales) campus interviews in India, live at **https://pradyumngoenka.github.io/mckinsey-prep/**

I built it while preparing for that interview. It does three things:

- **The interview loop.** What each stage is, from the application screen through the Solve assessment, the personal experience interview, the problem-solving case and the expertise interview, based on McKinsey's published careers guidance. It also says plainly which parts of that loop are confirmed for this role and which are the general shape.
- **A two-week prep plan.** What to do on each of the fourteen days, in order.
- **A live mock interviewer.** An AI interviewer that runs a real back-and-forth mock interview: a personal experience round, then a case it lets you work through rather than handing you the answer. You can add your CV as a PDF and it tailors the questions to your background - the PDF is read in the browser and email addresses and phone numbers are stripped before anything is sent, and the CV is never stored. Voice in both directions is optional. If the model endpoint is busy there is a scripted case to click through, and the interviewer prompt can be copied into any AI chat app instead.

## How it is built

One `index.html` file. No framework, no build step.

- Model calls go to a small Cloudflare Worker that holds the API key, so no key is in this repository. If the worker is unavailable the page falls back to a free public model endpoint.
- PDF text extraction uses PDF.js from a CDN.
- The only thing kept on your device is a record of which practice sets you have already used.

## Looking at it locally

Open `index.html`, or serve the folder:

```
python3 -m http.server 8000
```

The live interviewer needs the worker endpoint to answer; without it the scripted case still works.
