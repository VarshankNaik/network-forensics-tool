# Network Forensics Tool

## Project Documentation

### Features
- Provides real-time traffic analysis.
- Supports packet capturing and analysis.
- User-friendly interface for detailed reports.

### Tech Stack
- **Frontend:** React.js
- **Backend:** Node.js, Express.js
- **Database:** MongoDB
- **Deployment:** Docker, AWS

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/VarshankNaik/network-forensics-tool.git
   cd network-forensics-tool
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Set up the environment variables as required.
4. Start the application:
   ```bash
   npm start
   ```

### Project Structure
```
network-forensics-tool/
├── client/          # Frontend code
├── server/          # Backend code
└── docs/            # Documentation
```

### Development Phases
1. **Phase 1:** Requirements gathering and analysis.
2. **Phase 2:** Designing the system architecture.
3. **Phase 3:** Development and testing.
4. **Phase 4:** Deployment and feedback collection.

### Database Design
- **Users Table**: Stores user information and access levels.
- **Traffic Table**: Logs all traffic data for analysis.

### Usage Workflow
1. Users log in to the tool.
2. Start packet capturing.
3. Analyze captured packets.
4. Generate and download reports.

### Testing
- Unit tests using Jest for backend features.
- Integration tests for the complete workflow.

### Documentation References
- [Node.js Documentation](https://nodejs.org/docs/)
- [Express.js Documentation](https://expressjs.com/)

### License
This project is licensed under the MIT License.
