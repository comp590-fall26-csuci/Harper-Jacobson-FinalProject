# Harper-Jacobson-FinalProject
Joshua Jacobson and Dana Harper Final Project: Mealie Macro Calculator Feature - MacroCalc
# COMP590 DevOps Final Project — Mealie

**Dana Harper and Josh Jacobson** · CSUCI M.S. Computer Science · Fall 2026

We took [Mealie](https://github.com/mealie-recipes/mealie) 3.31.0 — a self-hosted recipe
manager with a Python FastAPI backend and a Vue 3 / Nuxt 4 frontend — built it from
source, mirrored it onto a self-hosted Gitea forge with a working CI/CD pipeline,
provisioned a reproducible development environment with Ansible, and shipped a new feature through that
pipeline to a tagged release.

This repository is the combined record. Everything is on `main`, in `FinalProject/`. Both of us committed directly. 

---

## Deliverables by task

| Task | Requirement | Where it is | Evidence |
| --- | --- | --- | --- |
| **1** | Download, build and run an open-source project from source; document deviations from the project's own instructions | `FinalProject/task1/` | `task1-build.cast`, `task1-run.cast` (asciinema), `task1-mealie-running.mp4`, and the Task 1 section of `FinalProject/DEVIATIONS.md` |
| **2** | Host a mirror on a self-hosted forge with a runner; Actions that build, run and test on pull requests; merges blocked on failure; reproducible with Ansible | `FinalProject/ansible/`, `FinalProject/task2/` | `vps-playbook.yml` (two plays: forge and runner), branch-protection screenshots, blocked and allowed merge screenshots, and `task2-ansible-rebuild.cast` — a full rebuild onto a bare droplet ending with a second run at `changed=0` |
| **3** | Reproducible development environment that builds, runs and tests the software; a new feature; a pull request showing CI/CD working, with screenshots of each stage; a release, recorded | `FinalProject/task3/` | `project-setup/` — Ansible playbook, inventory, `Task3Ansible.cast` and a screenshot of Mealie running after the provisioned build; nine pipeline screenshots across three pull requests; `task3_10_release.png`; `task3-feature-demo.mp4` of the feature working; `feature-source/` with the code and the CI workflow |
| **4** | Presentation documenting the work, with an SDLC slide | `FinalProject/task4/` | Slide deck as presented, in `.pptx` and `.pdf` |

`FinalProject/DEVIATIONS.md` is the main written deliverable: every dependency,
challenge and resolution across all four tasks, with causes and fixes.
`FinalProject/README.md` is the detailed walkthrough of the system and how to reproduce
it.

---

## The feature

**MacroCalc** is a nutrition calculator for Mealie. It reads a recipe's ingredient list,
matches each ingredient against USDA FoodData Central, asks the user to confirm every
match and weight, and writes per-serving totals into the nutrition fields Mealie already
has.

It is deliberately stateless — two endpoints that compute and return, no database
writes, no migration:

| Endpoint | Purpose |
| --- | --- |
| `POST /api/nutrition/candidates` | Parses each ingredient line and returns candidate USDA foods with a suggested gram weight |
| `POST /api/nutrition/calculate` | Totals the confirmed selections, divided by servings |

26 unit tests cover the arithmetic between USDA's response and Mealie's fields — the
place where a quiet mistake produces plausible, wrong numbers. Shipped as three pull
requests, each through the full pipeline, then tagged and released as
`v3.31.0-macrocalc.1`.


---

## Contributions

**Dana Harper** — Task 1 source build and documentation; Task 2 in full: the Gitea forge
on a DigitalOcean droplet with Caddy and Let's Encrypt, the Gitea Runner on a Debian VM,
the CI workflow, branch protection, and the two-play Ansible playbook that provisions
both machines from bare metal; the MacroCalc feature, backend and frontend, with its
tests and release. Individual repository:
[Dana_Harper](https://github.com/comp590-fall26-csuci/Dana_Harper).

**Josh Jacobson** — Task 1 initial testing using docker compose to build and run the
mealie environment using their docker files from docker hub.  This allowed the initial
exploration of the software and gave us an understand of how it worked and where our new
feature should be added.
Task 3's reproducible development environment: an ansible playbook
that installs all of the dependencies of mealie and prepares it to be built and run using
Mise. It also creates an .env file using variables set within the hosts.ini

---

## Reproducing this

`FinalProject/README.md` has the full detail. In short:

**The application** needs system packages Mealie does not document — `python-ldap` has
no wheel for the pinned Python 3.14, so it compiles from source:

```bash
sudo apt install -y build-essential pkg-config \
    libldap2-dev libsasl2-dev libssl-dev libffi-dev curl git
```

**The development environment** — the Ansible route, which handles the prerequisites for
you:
```bash
cd FinalProject/task3/project-setup
# fill in USDA_API_KEY, DEFAULT_EMAIL and DEFAULT_PASSWORD in hosts.ini
ansible-playbook -i hosts.ini Setup.yaml
```
Then `mise run py` and `mise run ui` start the backend on port 9000 and the frontend on
3000. The USDA key is free from [api.data.gov/signup](https://api.data.gov/signup);
without it the two endpoints return HTTP 501 with an explanatory message rather than
failing obscurely.

**The infrastructure** rebuilds from nothing:
```bash
cd FinalProject/ansible
ansible-playbook -i vps-hosts.ini vps-playbook.yml --ask-vault-pass
```
Credentials are in an `ansible-vault` encrypted file, so the vault password is required.
No snapshots were taken of the forge: the playbook is the backup, and
`task2-ansible-rebuild.cast` records it rebuilding a bare droplet end to end.

**The feature** needs a free API key from
[api.data.gov/signup](https://api.data.gov/signup), set as `USDA_API_KEY` in `.env`.
Without it both endpoints return HTTP 501 with an explanatory message rather than
failing obscurely.

---

## What this project taught

Every significant problem was an environment or process problem, not a coding problem.
Three worth naming:

**A quality gate has to live on the server.** We could not commit a deliberate lint
error to demonstrate the pipeline, because the pre-commit hook fixed it first — then
`--no-verify` bypassed the hook in one keystroke. The hook is a developer convenience;
the branch protection rule is the enforcement.

**"It worked" and "it's reproducible" are different claims.** Running the playbook a
second time exposed two defects a first run cannot: an unguarded `swapon`, and a `ufw`
check that tested a command whose output never contained the thing being checked. You
only earn the second claim by running it twice.

**A test suite that passes because it ran nothing is worse than one that fails.** Mealie
sets `python_classes = '*Tests'`, inverting pytest's default. Conventionally named test
classes were imported without error and silently collected as zero tests.

---

## A note on the forge

The Gitea instance was hosted on a DigitalOcean droplet that has since been destroyed,
so the links to pull requests and the release page are no longer live. The screenshots
in `task2/` and `task3/` are the record of them. The repository history itself survives
in a local clone and the Ansible playbook rebuilds the forge from nothing, so the system
is reproducible even though that particular instance is gone.
