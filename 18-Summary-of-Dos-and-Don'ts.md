# Summary of Dos and Don'ts

 1. Do familiarise yourself with this quality reference, (so that you fully understand these dos and don'ts).
 2. Do manage life-cycle costs by requiring teams to agree standards of code hygiene (such as these dos and don'ts).
 3. Do communicate general design constraints, and identify different constraints affecting different types of code.
 4. Do have a clearly specified set of target environments.
 5. Do select and maintain a viable re-usability strategy.
 6. Don't embed platform dependencies into business logic. 
 7. Do use encapsulation to hide complexity, and consider matching architectural components with domain expertise.
 8. Do adopt a balanced architecture with decomposition in layers (depth and width guided by less-than-five rule).
 9. Do apply PIMPL pattern to decouple client from implementation, and to allow each to change independently.
10. Don't use Boost unless (e.g. at 4) you really have a strong reason, and until you have considered alternatives.
11. Do identify cross-cutting issues and have a consistent response to them.
12. Do use utf8-everywhere paradigm. 
13. Do use RAII, and structured exception handling.
14. Do prepare a logging strategy early.
15. Do use test-driven development.
16. Do set and track test coverage targets.
17. Don't let platform dependencies limit portability of tests of business logic.
18. Don't include platform headers in business logic code.
19. Do use ISO C++17 with STL and GSL for business logic.
20. Do provide domain specific functional support libraries.
21. Don't expect RAII techniques to restore system state (processes can be signalled to stop abruptly).
22. Do develop unit tests in parallel with deliverable code.
23. Do consider unit tests and deliverable code as _integral_ when planning and budgetting.
24. Do extent unit tests to maintain and improve coverage.
25. Do regularly measure unit test coverage.
26. Don't check-in code without an assessment procedure.
27. Do include peer review as a check-in time requirement.
28. Do include unit-test results as a check-in time requirement.
29. Do invest in people. Select the _best possible_ tools, and provide time and budget for training.
30. Don't expect to learn modern c++ _on-the-job_.
31. Do take time to revise templates. To troubleshoot your code effectively it helps to read and understand STL.
32. Don't rely on comment statements for code understanding, and don't over comment.
33. Do use intellisense to comment public class functions parameters and return values in headers.


