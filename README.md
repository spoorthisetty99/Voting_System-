# Cat vs Dog Voting App (Kubernetes)

This is a simple **Cat vs Dog voting application** built using **Kubernetes**.

Users can vote for a cat or a dog from a web page, and the results are shown on another page.

---

## Architecture

  - A front-end web app in Python which lets you vote between two options
  - A Redis which collects new votes
  - A .NET worker which consumes votes and stores them in…
  - A Postgres database backed by a Docker volume
  - A Node.js web app which shows the results of the voting in real time

---
Open the app

Voting page:

```minikube service vote```

<img width="1019" height="888" alt="Screenshot 2026-01-07 141751" src="https://github.com/user-attachments/assets/f6a965c0-47a0-499f-ac6a-6409ecf6511c" />


Result Page

```minikube service result```

<img width="1011" height="885" alt="Screenshot 2026-01-07 141806" src="https://github.com/user-attachments/assets/5e88f5c2-96a5-4943-aa6a-5e400255c0c4" />


💻 Terminal Output

Example showing Pods running:


<img width="1001" height="473" alt="Screenshot 2026-01-07 123740" src="https://github.com/user-attachments/assets/002745dd-9e51-4507-9813-68c47170c301" />
<img width="999" height="458" alt="Screenshot 2026-01-07 123746" src="https://github.com/user-attachments/assets/4e1414ab-ebcf-4d79-b09f-409b35f9d8dd" />
