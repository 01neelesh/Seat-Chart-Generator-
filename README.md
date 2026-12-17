# EXAM SEATING / CHART GENERATOR

<p align="center"><strong>FROM STUDENT ROSTERS TO PRINTABLE SEATING PLANS</strong></p>
<p align="center"><code>REACT</code> · <code>TAILWIND CSS</code> · <code>EXAM OPERATIONS</code></p>

The frontend for an exam seating-chart project. It is intended to help organise student and room information, preview allocations, and prepare printable seating charts. The repository is one part of a wider project that also includes a Java/Spring Boot API and a Java seating-arrangement application.

## Project links

- [Frontend repository](https://github.com/01neelesh/Seat-Chart-Generator-)
- [Spring Boot API](https://github.com/01neelesh/Exam-Seating-Arrangement-api)
- [Java seating application](https://github.com/01neelesh/Exam-Seating-Arrangement-)

## Intended workflow

1. Import student information.
2. Configure or import room layout and capacity.
3. Choose an allocation ordering, such as roll-number or alphabetical order.
4. Preview the proposed seating chart.
5. Generate or download the resulting chart through the configured application flow.

The exact availability of each step depends on the current frontend/API integration in the repository.

## Technology

- React
- Tailwind CSS
- JavaScript
- Project assets and UI components in `src/` and `public/`

## Run locally

**Prerequisite:** Node.js and npm.

```bash
git clone https://github.com/01neelesh/Seat-Chart-Generator-.git
cd Seat-Chart-Generator-
npm install
npm start
```

If the project scripts differ in your environment, check the `scripts` section of `package.json`.

## Repository map

```text
src/       Application source and UI
public/    Static assets
package.json  Dependencies and scripts
```

## Next engineering steps

- Add a sample student file and room-layout template.
- Document the frontend-to-API contract and expected payloads.
- Add validation and clear error states for malformed spreadsheets.
- Include reproducible screenshots or a short demo.
- Add tests for allocation previews and export flows.

---

An evolving project focused on reducing repetitive exam-administration work.