# Summary of Dos and Don'ts

 1. Do familiarise yourself with this quality reference, (so that you fully _understand_ these dos and don'ts).
 2. Do manage life-cycle costs by requiring teams to agree standards of code hygiene (such as these dos and don'ts).
 3. Do communicate general design constraints, and identify different constraints affecting different types of code.
 4. Do make unit testing and peer reviewing an integral part of every developer's job.
 5. Do measure track and try to improve unit test and peer review coverage and effectiveness.
 6. Do have a clearly specified set of target environments.
 7. Do select and maintain a viable re-usability strategy.
 8. Don't embed platform dependencies into business logic. 
 9. Do use encapsulation to hide complexity, and consider matching architectural components with domain expertise.
10. Do adopt a balanced architecture with decomposition in layers (depth and width guided by less-than-five rule).
11. Do apply PIMPL pattern to decouple client from implementation, and to allow each to change independently.
12. Don't use Boost unless (e.g. at 4) you really have a strong reason, and until you have considered alternatives.
13. Do identify cross-cutting issues and have a consistent response to them.
14. Do use utf8-everywhere paradigm. 
15. Do use RAII, and structured exception handling.
16. Do prepare a logging strategy early.
17. Do use test-driven development.
18. Do set and track test coverage targets.
19. Don't let platform dependencies limit portability of tests of business logic.
20. Don't include platform headers in business logic code.
21. Do use ISO C++17 with STL and GSL for business logic.
22. Do provide domain specific functional support libraries.
23. Don't expect RAII techniques to restore system state (processes can be signalled to stop abruptly).
24. Do develop unit tests in parallel with deliverable code.
25. Do consider unit tests and deliverable code as _integral_ when planning and budgetting.
26. Do extend unit tests to maintain and improve coverage.
27. Do regularly measure unit test coverage.
28. Don't check-in code without an assessment procedure.
29. Do include peer review as a check-in time requirement.
30. Do include unit-test results as a check-in time requirement.
31. Do invest in people. Select the _best possible_ tools, and provide time and budget for training.
32. Do express important checklist points in multiple ways to provide clarity, emphasis and attention.
33. Don't expect to learn modern c++ _on-the-job_.
34. Do take time to revise templates. To troubleshoot your code effectively it helps to read and understand STL.
35. Don't rely on comment statements for code understanding, and don't over comment.
36. Do use intellisense to comment public class functions parameters and return values in headers.
37. Do use smart pointers and avoid raw pointers (except with legacy API's).
38. Don't try to learn modern c++ on-the-job.
39. Do take time to study modern c++ language, STL and GSL.
40. Do take time to understand C++ Core guidelines, and use static analyzers to assess your code.
41. Do read and assess UTF-8 manifesto, and follow utf-8 everywhere programming rules.
42. Don't embed naked operating system calls into business logic.
43. Do continously attend to analysis and design in agile projects
44. Do regularly assess and manage structure and modularity.
45. Don't choose a flat architecture, but do balanced decomposition, in some depth, to _less-than-five_ guidelines.
46. Do watch for emerging trends in interface counts and complexity.
47. Do establish early how language and tools (eg namespaces and libraries) will act as containers for architectural components.
48. Don't forget that goal of encapsulation is to hide complexity, and to limit (localize) need for specific domain expertises. 
49. Do invest time in selecting the best names for component libraries classes functions and data members.
50. Do recognise difficulties in making name selection as a strong indicator of a weakness in design concept or decomposition.
51. Don't use acronyms or short forms in names.
52. Don't write functions that are much longer than the number of lines visible in the editing window. 
53. Do write short file and class header comments, and include reference links to design support material.
54. Do indicate known limitations with //FIXME: and //TODO: comments
55. Do use intellisense comments in headers to document public class interface.
56. Do use intellisense comments in source files to document encapsulated functions and data.
57. Do design and implement so that business logic can be rehosted at reasonable cost.
58. Do design and implement so that support logic can be re-used on other projects.
59. Don't get hung up on perfect portability if this isn't a recognized (budgetted) pre-requisite.
60. Do start test driven development immediately.
61. Don't extend feature content without adding unit tests to cover new features.
62. Do monitor test coverage regularly, and set goals to continuously improve.
63. Don't allow technical debt to accumulate.
64. Do select a unit test framework that will remain viable for the anticipated life-cycle of the solution.
65. Do accommodate your answer to cross-cutting issues in unit tests.
66. Do use utf8-everywhere coding paradigm in unit tests.
67. Do consider unit test support libraries, and building a mock-up framework to assist stateful unit testing.
68. Do identify limit and isolate stateful behavior, and favour stateless design for classes.
69. Do use PIMPL to localize legacy code styles and use of legacy and system API's.
70. Do rigorously apply UTF-8 everywhere, STL GSL and ISO C++ in (.hpp) public interfaces for PIMPL classes.
71. Do use precompiled headers and #pragma once.
72. Do explicitly include the headers used by headers (.hpp) in the headers themselves.
73. Do explicitly include the headers used by source (.cpp) in the source files themselves.
74. Don't include platform headers in project headers (.hpp). Restrict platform header use to PIMPL .cpp files.
75. Do peer review to confirm asppropriate rule-of-five and rule-of-zero design choices.
76. Do apply C++ Core guidance using static analysers frequently, or at build time.
77. Do use RAII as primary strategy for avoiding memory leaks.
78. Don't rely on RAII techniques to restore system state. (consider also need for signal handlers). 
79. Do exploit RAII by favouring structured exception handling and throwing std::exceptions when unmanaged errors arise.
80. Do consider adding locus/context to exceptions (_see error::context_) to accelerate time to fix.
81. Do favour smart pointers and spans, over use of raw pointers. 
82. Do make good use of auto type derivation.
83. Don't use explicit gsl::as_span on a vector when an automatic typecast is implicit.
84. Do take time to study STL features and use patterns, with emphasis on containers and algorithms.
85. Do take time to study and understand templates, so you can read and follow STL implementations.
86. Do use precompiled header as a place to disable C++ Core false positives and unwanted warnings. 
87. Do apply a logging strategy that is not locked to a specific logger implementation.
88. Do consider all the dos and don'ts from "Effective Modern C++".
89. Do keep records and make regular (e.g. quarterly quality reports) giving trends in test coverage, peer review results and bugs found.
90. Do regularly assess quality reports and use them to attend to any systematic process weakeness they indicate.
91. Do occasionally assess quality reports to reconsider value of sub-classification of issues to identify common causes. 

