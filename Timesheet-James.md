**Total time**: 252h15min (Sprints 1-9)

[TOC]

## Sprints 1-3

**Sprint Total**: 91h15min

| Date     | Time (hh:mm) | Primary Activity | Comment |
|----------|--------------|------------------|---------|
| 06.03.23 | 02:00 | Proseminar | Initial proseminar. |
| 07.03.23 | 02:00 | Workshop | SE workshop 1. |
| 08.03.23 | 02:00 | Lecture | SE workshop 2. |
| 09.03.23 | 02:30 | Project Overview | Read project description and started software concept. Collaboratively worked on the entity diagram and UML. |
| 12.03.23 | 04:00 | GUI Sketches | Created Figma mood board and worked on software concept. |
| 13.03.23 | 02:30 | Project Meeting | Collaborative work on software concept and wiki. |
| 15.03.23 | 04:00 | Software Concept Update | Improved GUI mockups, improved Wiki structure, added issues for all major frontend tasks, and worked on software concept use cases. |
| 21.03.23 | 03:15 | Structural Wireframes | Created Figma project and reusable component and mocked Dashboard |
| 23.03.23 | 02:00 | Code Review and Wireframes | Reviewed !4 and created a second version of the dashboard with activity log |
| 25.03.23 | 11:15 | Structural Wireframes | Researched similar designs and created structural wireframes for the greenhouse overview, photo gallery, admin home, and user management pages (#13) |
| 26.03.23 | 12:15 | Structural Wireframes & API Definition | Integrated team feedback into existing wireframes and added structural wireframes for user, greenhouse, and access point management (#13). Then defined REST API format for all frontend routes in Postman (#31 ). |
| 27.03.23 | 02:45 | REST API Wiki documentation & team meeting | Wrote additional Wiki page explaining REST docs and team planning meeting |
| 28.03.23 | 04:00 | Documentation and wireframes | Updated GUI documentation and wiki, remade greenhouse settings menu wireframe, and added wireframes for photo upload and logs |
| 29.03.23 | 10:30 | React Integration | Integrated React with backend (!9, !10, !11), created an initial mock API server (!12), theme research, and added structural wireframe for login |
| 30.03.23 | 11:00| API Mocking | Added documentation and better typing for mock API server (!12), added frontend models (!15), frontend error context (!16), frontend mock API factories (!17), and reviewed !8 |
| 31.03.23 | 10:45| Skeleton Frontend & Sidebar | Added Sonarqube to the frontend in !9 and built skeleton components, routes, and tests for all frontend pages (!18). Then added sidebar (!20), and global app context (!21), and added more mock REST routes (!23). |
| 01.04.23 | 02:30 | Planning & Code Review | Created frontend issues for [Sprint 4](https://git.uibk.ac.at/informatik/qe/swess23/group4/g4t3/-/milestones/6#tab-issues), reviewed and bugfixed !19, and reviewed !24 |
| 02.04.23 | 2:00 | Project Management | Further project planning, feedback on sequence diagrams, reviewed !25 and !26, and bugfixed and merged sprint 3 release (!14) |
 
## Sprint 4

**Sprint Total**: 69h30min

| Date     | Time (hh:mm) | Primary Activity | Comment |
|----------|--------------|------------------|---------|
| 03.04.23 | 06:30 | Skeleton Components| Reviewed !27, created header (!28 ) and dashboard skeleton (!29), and started high-fidelity wireframes |
| 04.04.23 | 06:30 | Design | Completed high-fidelity wireframes iteration (#18), created frontend M3 colour theme, and implemented it in the frontend (!31) |
| 05.04.23 | 03:30 | Git Admin and UI | Responded to review comments and merged !28, !29, !31, did a 2nd review of !19, improved high-fidelity wireframes (closing #18), and removed hardcoded theme values from the frontend (!33)  |
| 07.04.23 | 09:45 | Frontend Implementation | Added a sortable, filterable, editable table component (!34), admin home page (!35), app favicon and logo (!36), greenhouse view header (!37), breadcrumbs component (!38), and started work on typography (!39).  |
| 08.04.23 | 05:45 | Frontend Implementation | Finished typography (!39), added gallery view (!40), and added confirmation dialog (!41) |
| 09.04.23 | 09:15 | My Greenhouses Page | Fixed and merged !33, !34, !37, !38, !39, and !41. Then added initial My Greenhouses page (!43, !44, !45) |
| 10.04.23 | 08:00 | Greenhouse Pages | Fixed dev (!48),reviewed !30 and !47, and added greenhouse data table (!49), dashboard status donuts (!50), and greenhouse overview skeleton (!51) |
| 11.04.23 | 04:00 | Bugfixing | Git admin, fixed hanging pipeline on !49,  and fixed and merged !43 and !44 |
| 12.04.23 | 03:15 | Code Reviews and Refactoring | Minor fixes for !51, reviewed !52, added greenhouse values to the dashboard (!54), added initial access point management table (!55), and removed hardcoded roles and page titles from the frontend (!56) |
| 12.04.23 | 00:45 | Greenhouse Graph | Start implementing line graph to view historical greenhouse data (!58) |
| 14.04.23 | 08:15 | Frontend Greenhouses and UI | Implemented review suggestions in !54, !55, and !56, finished initial greenhouse graph (!58), fixed tests failing on dev (!59), added initial sensor station management (!61), and improved sidebar (!62) |
| 15.04.23 | 00:45 | Git Admin | Merged !56, !59, and !61 and 2nd review of !57 |
| 17.04.23 | 03:15 | PS and Frontend Implementation | Proseminar 3 and added access to some frontend pages without logging in (!68) |

## Sprint 5

**Sprint Total**: 16h30min

| Date | Time (hh:mm) | Primary Activity | Comment |
|------|-------------|------------------|---------|
| 22.04.23 | 02:45 | MR Admin | Reviewed !69 and !72 and bugfixed !58, !62, and !68 |
| 23.04.23 | 00:15 | MR Admin | Second review of !72 and merged !58, !62, and !68 |
| 24.04.23 | 00:30 | MR Admin | Bugfixed and reviewed !79 |
| 24.04.23 | 02:15 | Frontend Tables | Added sensor station and access point statuses to frontend tables (!81) and ability to view and remove sensor stations from access points (!83) |
| 26.04.23 | 02:15 | Photo Upload | Added initial photo upload router and component (!84) |
| 27.04.23 | 08:30 | Frontend Implementation | Finished photo upload skeleton (!84), snackbar improvements (!90), prepared release (!85), fixed bug when tables are empty (!94), added initial QR code generation (!93), and improved login page UI (!95) |

## Sprint 6

**Sprint Total**: 14h15min

| Date | Time (hh:mm) | Primary Activity | Comment |
|------|-------------|------------------|---------|
| 30.04.23 | 02:00 | Frontend Implementation | Fixed and merged QR codes (!93) and fixed all easy frontend sonarqube issues (!100) |
| 01.05.23 | 04:45 | Greenhouse Values | Added radial charts to preview greenhouse temperature, humidity, and illuminance (!103) and added initial photo upload functionality (!105) |
| 02.05.23 | 03:30 | Greenhouse Functionality | Improved error page UI (!106), added component skeleton for adding new sensor stations (!107), and added ability to edit sensor station aggregation period (!108) |
| 04.05.23 | 02:30 | Greenhouse Functionality | Added error handling for login and greenhouse pages (!100) and ability to assign and unassign gardeners from greenhouses (!111) |
| 05.05.23 | 01:30 | Bugfixes and Git Admin | Fixed and merged !93, !95, !100, !103, !105, !106, !107, !108, and !111 |


## Sprint 7

**Sprint Total**: 40h15min

| Date | Time (hh:mm) | Primary Activity | Comment |
|------|-------------|------------------|---------|
| 08.05.23 | 01:00 | Proseminar | - |
| 10.05.23 | 00:45 | Connect Frontend and Backend | Updated frontend models for access points and sensor stations (!131)  |
| 13.05.23 | 01:00 | Connect Frontend and Backend | Further frontend model updates (!131)  |
| 14.05.23 | 06:15 | Frontend Implementation | Reviewed !112, more work on integrating the frontend and backend (!131), connected photo upload with the rest of the frontend (!135), and improved greenhouse metric display (!136)  |
| 15.05.23 | 05:45 | Add greenhouses and sensor stations | Bugfixed and merged (!131), added dialog contents for pairing with a sensor station (!140), and added functionality for confirming pairing with an access point (!140)  |
| 16.05.23 | 04:45 | Frontend Implementation | Team meeting (1h), began integrating live photo upload (!143), and improved frontend loading states (!144), table styles (!145), and error handling (!146) |
| 17.05.23 | 03:30 | Frontend Implementation | Reviewed !147 and !148, added logs page to frontend (!149), and more work on photo upload (!143) |
| 18.05.23 | 11:30| Frontend Implementation | Team meeting (5.5h) and work at home (6h) - finished !143, !154, !156, !158, !160, !162, !163, !165 and reviewed !157, !164, !168, and !167  |
| 19.05.23 | 05:45 | Frontend Implementation | UI improvements (!166, !170, !171, !172, !176), improved table filtering (!173), and reviewed !169 and !175 |

## Sprints 8 - 9

**Sprint Total**: 20h30min

| Date | Time (hh:mm) | Primary Activity | Comment |
|------|-------------|------------------|---------|
| 31.05.23 | 00:30 | Project Planning| Created and assigned issues for all non-ok acceptance tests |
| 08.06.23 | 00:30 | Git Admin | Reviewed !179 x 2 |
| 10.06.23 | 00:15 | Git Admin | Prepared sprint 8 release |
| 15.06.23 | 07:15 | Acceptance Test Bugfixes | Started fixing acceptance test bugs (!192, !193, !194) and added more frontend tests (!196) |
| 18.06.23 | 03:00 | Git Admin | Bugfixes for !194 and !196, reviewed !198 and !199, and fixed table filtering (!201) and remaining sonarqube issues (!202) |
| 19.06.23 | 01:00 | Proseminar | Status updates and investigated #183 |
| 20.06.23 | 01:00 | Documentation | Reviewed !204, created release (!206), and reviewed component and deployment diagram  |
| 21.06.23 | 02:30 | Documentation | Reviewed !210 and !211 and updated final project documentation  |
| 22.06.23 | 02:00 | Git Admin | Wiki updates, worked on final presentation, reviewed !212, updated readme (!213), and merged release (!206) |
| 23.06.23 | 02:30 | Final Presentation | Final presentation setup & ceremony |