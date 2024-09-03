## Requirements

### User Story

Functional:

1. As a service provider, I want to be able to verify user email addresses so that I can prevent spam or other abuse.
1. As a service provider, I want to be able to verify user email addresses so that I can provide a ticketing system or other outlet.
1. As a service provider, I want to be able to provide a "hop" for ticketing outlets/similar so that the workflow is the same every time.
1. As a service user, I want to be able to see confirmation that my hopped email or ticket was delivered so that I know it is not going to the void.
1. As a service user, I want to be able to easily perform my email verification instead of having ambiguous prompts that are hard to read.

Non-functional:

1. As a service provider, I want there to be an interface specifically for creating challenges and sending them as emails so that I can support any variety of these requests.
1. As a service provider, I want to create an individual server connection to handle each request in order to prevent workers from having to compete for a use of the connection.
1. As a service provider, I want to provide TLS for my mailserver to prevent abuse.
1. As a service provider, I want to be able to configure CORS addresses to prevent misuse by attackers.
1. As a service provider, I want to routinely remove outdated challenges in order to prevent clutter.
1. As a service provider, I want to be able to configure timeout on the application's email features as this may differ between use cases.
1. As a service provider, I want to be able to configure how long challenges are valid for.

Constraints:

1. Python programming language.
1. FastAPI, Pydantic, and SQLAlchemy for user interface.
1. smtplib with TLS for email.

### Use Case

#### Submit Email for Verification

Main Success:
1. User interface is executed with a properly formatted email address.
1. A 200/OK response is provided, as well as a unique challenge ID

Extension 1: Invalid email address
1. User interface is executed with an improperly formatted email address.
1. A 400 response is provided with a related message.

Extension 2: AuthMail was unable to send message (SMTPConnectError | TimeoutError | SMTPSenderRefused)
1. User interface is executed with a properly formatted email address.
1. A 503/Service Unavailable response is provided with a message describing the issue.

Extension 3: AuthMail was unable to deliver message (SMTPDataError | SMTPRecipientsRefused)
1. User interface is executed with a properly formatted email address.
1. A 400/Bad Request response is provided with a message describing the issue.

#### Submit response for challenge

Main Success:
1. User interface is executed with an existing challenge ID/email address pair and matching response
1. A 200/OK response is provided

Extension 1: No such challenge
1. User interface is executed with non-existent challenge ID/email address pair
1. A 404/Not Found response is provided explaining that challenges expire after {} minutes

Extension 2: Invalid response
1. User interface is executed an existing challenge ID/email address pair but without correct response
1. A 400/Bad Request response is provided explaining that the challenge must be resubmitted

## Design

![Latest UML](https://github.com/mwhicks-dev/authmail/blob/main/docs/uml.png?raw=true)