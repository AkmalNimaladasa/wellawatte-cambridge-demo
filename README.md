# Cambridge Tutor · Wellawatte

Private, unofficial website concept for Mrs. Raza's Cambridge tutoring. Five static HTML pages with no build or install needed to serve them. This concept is not affiliated with Cambridge International Education or approved by the tutor.

## Run the demo

```bash
python3 -m http.server 8000
```

Open http://localhost:8000/ from the directory containing index.html. The pages are Home, Classes, Approach, Classroom, and Enrol. The original 3D illustration is rendered on canvas; the site pauses motion offscreen and supports reduced-motion preferences. Sound is off until enabled. The WhatsApp form opens a draft only and does not collect contact details.

Instagram posts are loaded on demand from public permalinks; the direct post links remain available if Instagram doesn't allow an embed. No Instagram images are downloaded or redistributed. Confirm content, timetable, contact and consent with the tutor before sharing or making the concept public. The sample approach copy is proposed, not a verified claim about the tutor's current teaching practice.

## Edit and rebuild

Edit `build.py` to change page copy and shared structure, then run `python3 build.py`. For visual and behavioral changes, edit `assets/style.css` and `assets/site.js`. All internal URLs are relative and work under a repository path.

## GitHub

This is a clearly labelled, unofficial demo. GitHub source storage and a live GitHub Pages site are different. Confirm the audience and content before publishing a live site, and obtain permission before redistributing third-party images. No server, environment variables or API keys are required.
