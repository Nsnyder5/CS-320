# CS-320
CS 320 Software Testing Portfolio

This repository contains work from CS 320: Software Test, Automation, and Quality Assurance. It includes the Contact Service files from Project One and the Summary and Reflections Report from Project Two. These projects demonstrate my experience translating software requirements into Java code, developing JUnit tests, validating input requirements, and considering software quality throughout the development process.

How can I ensure that my code, program, or software is functional and secure?

I can help ensure software is functional by connecting each requirement to both an implementation and a corresponding test. In the Contact Service project, for example, I validated requirements such as a contact ID being non-null, no longer than 10 characters, unique, and non-updatable. I also tested the restrictions for first name, last name, phone number, and address, along with the service operations for adding, deleting, and updating contacts. JUnit tests allowed me to verify valid inputs with assertions and confirm that invalid inputs were rejected with assertThrows.

Secure and dependable software also requires defensive programming rather than assuming users will always provide valid data. The Contact class validates information before accepting it, while the ContactService prevents duplicate IDs and rejects invalid operations. Testing null values, field-length boundaries, duplicate IDs, and nonexistent records helped identify problems before they could affect the rest of the application. Although this project did not involve authentication, networking, or a database, it reinforced the importance of input validation, controlled data modification, and thorough testing as foundations for secure software.

How do I interpret user needs and incorporate them into a program?

I interpret user needs by turning written requirements into specific, measurable behaviors before I begin implementing them. Rather than treating a requirement such as "the contact ID cannot be longer than 10 characters" as a general guideline, I translate it into a concrete validation rule and create tests for both acceptable and unacceptable values. This makes it easier to determine objectively whether the program meets the customer's expectations.

I also consider how requirements relate to one another. For example, the contact ID must remain unchanged after a contact is created, while other fields can be updated. That distinction influenced both the class design and the methods available through the service. Using requirements as the basis for implementation and testing helps prevent assumptions from replacing what the customer actually requested.

How do I approach designing software?

My approach to software design begins with understanding the requirements and separating the system into components with clear responsibilities. In Project One, the Contact class is responsible for storing and validating an individual contact, while ContactService is responsible for managing contacts in memory. Keeping these responsibilities separate makes the code easier to understand, test, and maintain.

I also approach design with testing in mind. I consider normal use cases as well as boundary conditions and invalid inputs before considering a feature complete. During this course, I used techniques such as unit testing, boundary-value analysis, equivalence partitioning, and negative testing to evaluate my code from more than one perspective. Project Two reinforced that software quality is not something that should be added only at the end of development. Designing small, focused components, validating inputs early, and maintaining automated tests throughout development can reduce defects and make future changes safer and easier to manage.
