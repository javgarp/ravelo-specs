# Ravelo

>
> Zero Unverified Hiring Decisions for Zero Ghost Remote IT Jobs.
>

Ravelo is a verification middleware that performs trusted evaluation of technical proposals submitted through JobSniper. It leverages an AI agent running inside a Trusted Execution Environment (TEE) to independently assess candidate submissions and generate an objective technical score. Additionally, Ravelo validates the consistency and reasoning quality of human reviewer decisions.

The system combines both evaluation scores (agentic and human) and delivers the results to the applicant via email, accompanied by a cryptographic attestation.

## System Architecture

![System Architecture](images/ravelo-architecture.png)

## Sequence Diagram

![Sequence Diagram](images/ravelo-sequence.png)