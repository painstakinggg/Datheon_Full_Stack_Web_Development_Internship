# Datheon — Full-Stack Web Development Internship

A collection of selected projects completed as part of the Datheon Full-Stack Web Development Internship. Each selected task has a clearly named directory, its own source code, dependencies, and project-specific documentation.

## Projects

### Task 1 — Personal Developer Portfolio
**Live website:** https://iagboola.vercel.app  
**Source:** [task-1-portfolio/](./task-1-portfolio/)  
**Documentation:** [Task 1 README](./task-1-portfolio/README.md)

A responsive personal portfolio presenting my background, technical skills, selected work, and contact information. Includes theme switching, project showcases, contact options, and a downloadable resume.

**Technology:** React 19, TypeScript, Vite, Tailwind CSS v4, Motion, Lucide React.

### Task 2 — Taskflow Productivity Tracker
**Live website:** https://taskflow-datheon.vercel.app  
**Source:** [task-2-task-manager/](./task-2-task-manager/)  
**Documentation:** [Task 2 README](./task-2-task-manager/README.md)

A responsive task manager for organising personal, work, study, and health-related tasks. Supports task creation, editing, deletion, due dates, completion, search, category filters, productivity statistics, and browser localStorage persistence.

**Technology:** React 19, TypeScript, Vite, CSS, Lucide React, browser localStorage.

### Task 4 — Forma E-commerce Store
**Live website:** https://forma-datheon.vercel.app  
**Source:** [task-4-ecommerce-cart/](./task-4-ecommerce-cart/)  
**Documentation:** [Task 4 README](./task-4-ecommerce-cart/README.md)

A responsive storefront using product and category data from FakeStoreAPI. Includes search, category filtering, sorting, favourites, shopping bag controls, localStorage persistence, order totals, and simulated checkout.

**Technology:** React 19, TypeScript, Vite, CSS, Lucide React, FakeStoreAPI, browser localStorage.

> **Checkout note:** Forma is an internship demonstration. Checkout is simulated; it does not collect real payments, create backend orders, or transmit customer details to a server. Tax and shipping figures are demonstration assumptions.

## Repository structure

```text
Datheon_Full_Stack_Web_Development_Internship/
├── task-1-portfolio/       # Task 1 — Personal Developer Portfolio
├── task-2-task-manager/    # Task 2 — Taskflow Productivity Tracker
├── task-4-ecommerce-cart/  # Task 4 — Forma E-commerce Store
├── .github/                # Task build workflows
├── .gitignore
└── README.md
```

Each task directory contains its own application source and project configuration. To run a project locally, enter its directory, install dependencies, and run the development command:

```bash
cd task-1-portfolio
npm install
npm run dev
```

Replace the directory with `task-2-task-manager` or `task-4-ecommerce-cart` to run another task. For production builds, run `npm run build` from the selected task directory.

## Development approach
- Clear component structure and maintainable code
- Responsive layouts across desktop, tablet, and mobile
- Accessible controls, labels, and keyboard focus
- Loading, empty, and error states where applicable
- Practical documentation and setup instructions
- Testing and deployment appropriate to each application

AI-powered development tools were used selectively to support research, implementation, troubleshooting, and refinement. AI assistance formed part of the development workflow; the resulting code and project decisions were reviewed and integrated into the applications.

## Scope notes
- Task 1 is deployed at https://iagboola.vercel.app.
- Task 2 is deployed at https://taskflow-datheon.vercel.app.
- Task 4 is deployed at https://forma-datheon.vercel.app.
- Task 2 and Task 4 use browser localStorage for local persistence; this does not provide cross-device synchronisation or a remote database.
- Forma uses a public demonstration API and a simulated checkout. It is not a production payment or order-processing system.

## Author
**Ibrahim Opeyemi Agboola**

- GitHub: [@Painstakinggg](https://github.com/Painstakinggg)
- LinkedIn: [LinkedIn profile](https://www.linkedin.com/in/ibrahim-agboola-8607b5448/)
- Email: [painstaking.web@gmail.com](mailto:painstaking.web@gmail.com)

---

Built as part of the Datheon Full-Stack Web Development Internship, with a focus on practical implementation and continuous learning.
