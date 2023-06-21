This page contains information about continuous integration and testing in the project.

### SonarQube

SonarQube website: https://qe-sonarqube.uibk.ac.at

**Note**: To access the SonarQube website from outside the university network, you must be connected to the university's Cisco AnyConnect VPN (in short, this allows your computer to access internal university resources as if it were local). Instructions on how to set up the VPN connection can be found [here](https://www.uibk.ac.at/zid/netz-komm/vpn/anyconnect/)

After every push to the `main` and `dev` branches, the quality of the Spring Boot backend, React frontend, and Python Raspberry Pi code is automatically analyzed by SonarQube. This helps to identify potential bugs, security vulnerabilities, forgotten TODOs, "code smells" (hard-to-read or inefficient code), etc. beyond the analysis tools built into the IDE, and should be looked over at least once a week to keep technical debt from adding up.

![image](uploads/2e96c88530f549ab5e47c7c393196438/image.png)

There is also a code browser that makes it easy to find out which lines of code are covered by unit tests (green) and which are not (red).

![image](uploads/508340a078996c771397f0a72f014bf3/image.png)

Analysis results are accessible to all project members at https://qe-sonarqube.uibk.ac.at under the project named "g4t3". The login details for this website are the same as other university services such as OpenOLAT. Any problems found during code analysis can be given a severity level, assigned to different team members, either resolved or marked as false positive/WONTFIX, etc.