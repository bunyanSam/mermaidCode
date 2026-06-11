flowchart TD

A([Start]) --> B[User Accesses Home Screen]

B --> C[System Validates Permissions & Configuration]

C --> D{Valid?}



D -->|Yes| E[Display Sticky Header<br/>Logo<br/>Welcome Message<br/>Doctor Name<br/>Unit Details<br/>Notification Bell]



E --> F[User Performs Required Action]

F --> G[System Validates Data & Business Rules]

G --> H[Update Records & Refresh Screen]

H --> I[Show Confirmation / Status Update / Navigation]

I --> J([End])



D -->|No| K[Display Access Denied / Error Message]

K --> J