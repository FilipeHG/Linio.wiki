# Software Architecture guidelines

In 1978, Doug McIlroy, wrote in an article of the prestigious Bell System Technical Journal the main principles of the UNIX philosophy:

* Make each program do one thing well. To do a new job, build afresh rather than complicate old programs by adding new "features".
* Expect the output of every program to become the input to another, as yet unknown, program. Don't clutter output with extraneous information. Avoid stringently columnar or binary input formats. Don't insist on interactive input.
* Design and build software, even operating systems, to be tried early, ideally within weeks. Don't hesitate to throw away the clumsy parts and rebuild them.
* Use tools in preference to unskilled help to lighten a programming task, even if you must detour to build the tools and expect to throw some of them out after you've finished using them.

Almost 40 years later, Linio is borrowing these principles as the guidelines of our application architecture. We are moving away from a monolithic application model, towards a microservice oriented architecture. The components of this new architecture are being built in accordance to the principles listed above, where each component will be responsible for a single domain, exposing public interfaces that will allow other components to interact with it.

Scalability can be achieved by independently assessing the performance requirements of each component, separately. This is a big departure from the monolithic setup, where the whole platform had to be vertically scaled up and down in unison, producing large inefficiencies in resource utilization. The new platform makes it easier to adopt auto-scaling solutions, which can reduce our infrastructure costs significantly as well as automatically adapt to peaks in demand.

## Communication

There are two ways in which the components of the platform can interact with one another: synchronously and asynchronously. The latter will always be the preferred method as it will allow us to increase our fault-tolerance. A message queuing service will be used to transmit messages between applications as well as propagate events that need to be addressed by more than one application. Synchronous calls will only be used when an immediate response is required, as for example in the case of shipping cost calculation in the online store.

## Multiple stores

Linio operates in many different countries, each one with its own business requirements and complexities, a major challenge to our business process design. Another concern that needed to be addressed was that, to reduce development complexity and improve the maintainability of our applications, we needed to avoid multiple codebases and store-specific deployments. Therefore, one of the key strategies adopted in our application architecture is the support for store-based abstraction.

To respond properly to the unique needs of each store and keep our codebase versatile and easy to maintain, we focused on the implementation of feature toggles and store-specific configuration. Feature toggles are a set of patterns that allow our team to modify system behavior without changing code. Each store has its own configuration file within each of our microservices, which allows us to compose features to fulfill a specific business requirement.

Each microservice has its own database and is aware of all stores.

## Parametrization

One of the key strategies behind our high-availability, fault-tolerant, distributed application architecture is the design tied to a cloud-native environment. Our microservice applications employ an API-based collaboration model that allows modular, business process-oriented development approach. To reduce the friction during the development and deployment of these applications, however, several development and deployment processes must be implemented, to keep all teams synchronized. To do so, we implement the [12 Factor App](https://12factor.net/) methodology, used by major players in the software-as-a-service market, such as Salesforce and Pivotal.

The [12 Factor App](https://12factor.net/) methodology states that environment-specific application configuration should be stored in environment variables. That allows us to change configuration quickly, without requiring code changes or deploys. Due to the stateless nature of our architecture, that configuration is evaluated per-request.

## Language Support

Internationalization and localization support was a requirement since the first architecture drafts of our application. Even though Linio only operates on Spanish-speaking countries, there are differences in names, numbering, currency, date and time formats. Also, many countries have different perspectives on how some parts of the ecommerce experience should be named or explained to our customers.

With those concerns in mind, all systems support per-store internationalization and localization, on top of optional country-level specificity. Translation dictionaries can be stored and maintained in YAML or JSON files.

## Fault Tolerant Design

Within our highly-available environment, the frequency of events that can disrupt the user experience is drastically reduced. However, things can still go wrong and we need to be prepared. That is why our systems are designed with fault-tolerance from the ground up. We employ three main strategies depending on communication type and importance, aiming to stop cascading failure:

* Providing sane fallbacks.
* Gracefully degrading the operation.
* In critical scenarios, failing fast and following a rapid recovery strategy. With real-time availability, performance and synthetic transaction monitoring, we can make tough decisions and act faster.

Each microservice in our application architecture has different responsibilities, and therefore, employs different strategies when it comes to dealing with failure.

For example, in customer-facing applications, if we are unable to fetch up-to-date order and/or package information, we show the last known status. If we are unable to connect to our content management service, we gracefully degrade the page, by hiding the missing content blocks.

In checkout operations, if a payment method gateway fails to respond, we fail as fast as possible, with as much information as possible for the end user, to improve his/her experience and recover from that setback. If our data persistence layer fails during checkout, we take similar measures.

## Logging & Auditing

Within our applications, we respect and follow the eight syslog protocol logging levels defined in the RFC 54249: debug, info, notice, warning, error, critical, alert and emergency. The usage of those levels is enforced by adhering to a common interface described by the PHP Framework Interoperability Group in PSR-3.

In each application, the "debug" level is used to collect all information possible about each request: input, processing and output. Therefore, we have full visibility of each operation performed in all systems. This is critical and provides valuable information, especially for the analysis and monitoring of the checkout flow. Our practice of meticulous logging dramatically improves our threat monitoring and detection capabilities, allowing us to act quickly on unexpected events.

## Automated Testing

Automated software testing is one of the key processes in our application development life cycle. The large list of benefits includes: ease of maintenance, efficiency during refactoring of legacy code, reduction in time to find defects and the ability to uncover bugs that manual testing would not be capable of. However, obtaining consistent and effective results requires not only the right tools, but a combination of planning, commitment and well-trained professionals.

Our architects and technical leads advocate the usage of Test Driven Development (TDD), reducing the friction commonly involved with unit and integration test suites, allowing our developers to write production code and build a test infrastructure at the unit and lower-level integration layers to prove their code and receive fast feedback. All of this, focused on our strategic direction towards continuous innovation and agility.
