# Summary
This document goes over the organization structure of team uMigrate, as well as the roles and responsibilities of each sub-team. Any member of team uMigrate and can be on more than one sub-teams.

# Product Design Team (PDT)
The Product Design Team (PDT) is responsible for creating, developing, and evaluating new ideas and features for uMigrate, as well as evaluate existing ideas and look for ways to improve. PDT will also discuss organizational matters and will propose and implement changes to the structure of team uMigrate. All ideas created by members of PDT must be approved by the rest of PDT before being developed, and must be evaluated by PDT after the idea is being developed. PDT will focus on developing the high level components of the ideas, while the specific technical implimentations will be handled by the development teams. Once the idea has been evaluated and approved by PDT, it can then be passed to the development team leads. If the leads have any questions, comments, or concerns, they will share it with PDT and the idea may either be refactored and re-evaluated before passing it back to the leads, or the idea is discarded.

# Development Teams (Dev Teams)
The development teams (dev teams) are responsible for implementing the ideas created by PDT. Every dev team consists of 1 team lead and 3 - 5 developers. Each dev team will have weekly meetings to assign GitHub issues to each developer. These issues may involve writing clean and optimized code that will be merged to master via a pull request (PR), writing documentation on a component/feature of uMigrate, etc. Developers can also review another developer's PR thoroughly and approve if it meets the team's standards.

## Team Leads
The team leads are responsible for discussing the feasiblility of ideas passed by the PDT team. Any questions, comments, or concerns about an idea must be shared with the PDT team. Once the leads find that an idea is feasibile and no further questions need to be answered, each lead will take the ideas assigned to their dev team and have a roadmap meeting with their dev team. During the roadmap meeting, the dev team will break the ideas into smaller issues, and then plan the order of which the issues need to be accomplishd. Once the roadmap has been made, the team lead must share it with PDT and it must be approved before the dev team can begin working on the issues. Each team lead is also responsible for leading discussions and conversation with their dev team during meetings, as well as provide support to other developers by assisting with finding resources, reviewing PRs, giving feedback or recommendations, etc. Each team lead is also a developer and can take on issues to work on, but they are not required to take on the same quantity of work as other developers.

## Website
The website team is responsible for working on the uMigrate website. The website is made using React and is written in JavaScript.

## Mobile
The mobile team is responsible for working on the uMigrate mobile app. The mobile app is made using React Native and Expo CLI, and is written in JavaScript. The app supports both iOS and Android devices.

## API
The api team is responsible for working on the uMigrate API. The API is made using Django and is written in Python.

## Cloud-Operations (Cloud-Ops)
The cloud operations team (cloud-ops team) is responsible for working on the uMigrate cloud infrastructure. This includes the Azure Build/Release (CI/CD) Pipelines, PostgreSQL database, Ubuntu web server, web infrastructure dashboards, etc.

# UI Design Team (UI Team)
The UI design team (UI team) is responsible for creating prototypes of the mobile app and website for the mobile and website dev teams to implement. Prototypes will be created using Framer and must enhance the UX for the target audience and the UI must be aesthetically pleasing. Once a prototype has been created, it must be evaluated by the PDT before being passed to the mobile and website dev teams. PDT will share with the UI team any questions, comments, or concerns they have regarding a prototype, and the UI team will answer those questions and refactor the design.

# Cybersecurity Team (Sec Team)
The cybersecurity team (sec team) is responsible for evaluating uMigrate's protection level against cybersecurity attacks and providing recommendations to improve cybersecurity vulnerabilities. The sec team will also evaluate current cybersecurity practices of team uMigrate, such as password strength, storing passwords, secret keys, privacy, etc., and will provide recommendations to improve those practices. Any recommendation must be evaluated by the PDT before being passed to the dev teams. PDT will share with the sec team any questions, comments, or concerns they have regarding a prototype, and the sec team will answer those questions and refactor the recommendation.

# Administrative Team (Admin Team)
The administrative team (admin team) is responsible for managing the applications used by team uMigrate. This includes the uMigrate Discord server, uMigrate GCal, GitHub, etc. Admins will be required to configure any Discord bots that are on the uMigrate Discord server or Team-uMigrate GitHub. If an admin sees a way that team uMigrate can increase productivity, they can provide recommendations to the PDT team. Any recommendation must be evaluated by the PDT before being developed. PDT will share with the admin team any questions, comments, or concerns they have regarding a prototype, and the admin team will answer those questions and refactor the recommendation.
