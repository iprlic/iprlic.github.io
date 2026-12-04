---
layout: home
permalink: /post-quantum-aws/
lang: en
ref: post-quantum
sticky_cta:
  label: Book a call
  url: https://calendly.com/prlic/15min
image:
  path: /assets/img/og-image.png
  width: 1200
  height: 630
locale: en_US
title: Post-Quantum Cryptography Readiness for AWS
description: >-
  Find where your AWS environment still depends on RSA and elliptic-curve cryptography and move it to the NIST post-quantum standards, with fixed-price reviews from €1,500.

last_updated: 2026-12-04

header:
  compact: true
  title: Is your AWS environment ready for post-quantum cryptography?
  subtitle: Post-quantum readiness reviews, assessments and migrations on AWS
  text: >-
    On 2 December 2026 the US government urged organisations to accelerate the
    move to NIST's post-quantum standards, and Amazon, Anthropic, Apple,
    Cloudflare, Google, Microsoft, OpenAI and Oracle backed it in a joint
    statement. I find where your AWS estate still depends on RSA and elliptic
    curves, show what AWS already supports today, and plan the migration so it
    happens in your own account, under your own controls.
  action:
    label: What you get
    url: '#packages'
  proof:
    - Readiness review from €1,500 · 1–2 days
    - AWS Certified Security Specialty
    - Fixed price, in your AWS account

sections:
  - type: course-overview.html
    section_id: overview
    background_style: bg-subtle
    title: Why now, and what you get
    text: >-
      Quantum-resistant algorithms run on ordinary computers today, and AWS
      already supports them in key places. What most teams lack is a map of where
      classical cryptography sits in their own estate and a plan to replace it
      without breaking anything.
    columns:
      - title: Why now
        items:
          - NIST finalised the first post-quantum standards in August 2024 (FIPS 203 ML-KEM, FIPS 204 ML-DSA, FIPS 205 SLH-DSA)
          - US government guidance and an industry-wide joint statement (2 December 2026) call for accelerating the migration
          - Data captured today can be decrypted later ("harvest now, decrypt later"), so long-lived confidential data is exposed first
          - Regulated organisations will be asked about it in DORA, NIS2 and internal security reviews
      - title: What you get
        items:
          - An inventory of where RSA and elliptic-curve cryptography is used across your AWS environment and applications
          - A risk register ranked by data lifetime and exposure, not by algorithm name
          - What AWS already supports in your regions, such as hybrid ML-KEM TLS and ML-DSA signing keys in AWS KMS
          - A prioritised migration roadmap with quick wins, dependencies and owners
          - Infrastructure as code and SDK changes for the parts we migrate, if you want them done

  - type: course-overview.html
    section_id: packages
    title: Packages
    text: >-
      Fixed scope and fixed price. Start with the review and stop there, or carry
      on to the full assessment and the migration.
    facts:
      - label: Readiness review
        value: from €1,500
      - label: Readiness assessment
        value: from €5,000
      - label: Migration
        value: from €12,000
    columns:
      - title: "Readiness review · 1–2 days"
        items:
          - High-level review of your AWS architecture and its cryptographic dependencies
          - Which AWS post-quantum capabilities apply to you today
          - Risk summary and prioritised recommendations
          - A short roadmap you can act on, ideal for existing AWS environments and smaller estates
      - title: "Readiness assessment · 1–2 weeks"
        items:
          - Detailed cryptographic inventory across infrastructure and applications
          - TLS, PKI, KMS, IAM, identity and networking review
          - Third-party and SaaS dependency analysis
          - Risk register, target architecture and migration roadmap, with an executive presentation
      - title: "Migration · from 2–4 weeks"
        items:
          - Enabling supported post-quantum options (hybrid TLS, SDK and client upgrades, new key types)
          - Infrastructure as code changes and configuration updates
          - Compatibility and performance testing, monitoring and validation
          - Operational documentation and a handover session with your team

  - type: services.html
    section_id: scope
    background_style: bg-subtle
    title: What the assessment covers
    intro: >-
      The areas where classical public-key cryptography usually hides in an AWS
      environment.
    services:
      - title: Edge and network
        icon: fa-network-wired
        text: >-
          CloudFront, load balancers and API Gateway TLS policies, VPN and IPsec,
          VPC connectivity and service-to-service traffic.
      - title: Keys and certificates
        icon: fa-key
        text: >-
          AWS KMS, CloudHSM and key rotation, ACM and Private CA, and any internal
          PKI or certificates issued outside AWS.
      - title: Applications and identity
        icon: fa-lock
        text: >-
          TLS libraries and AWS SDK versions, JWT and token signing, SAML and OIDC
          with external identity providers.
      - title: Supply chain and data
        icon: fa-file-signature
        text: >-
          Code, artifact and container image signing in CI/CD, long-term data
          confidentiality, and third-party providers' post-quantum roadmaps.

  - type: faq.html
    section_id: faq
    title: Questions
    items:
      - q: Has RSA or elliptic-curve cryptography been broken?
        a: >-
          There is no public evidence that RSA-2048 or the common elliptic curves
          have been broken in practice, and the US agencies said the recent
          advances are not an immediate, widespread threat. The concern is time:
          data recorded today can be decrypted later, and replacing cryptography
          across a real estate takes years, so the migration has to start well
          before any break.

      - q: What does AWS already support?
        a: >-
          AWS KMS, AWS Certificate Manager and AWS Secrets Manager endpoints support
          hybrid post-quantum TLS that combines classical ECDH with ML-KEM, and AWS
          KMS offers ML-DSA signing keys and ML-KEM keys. AWS publishes the list of
          services with post-quantum TLS support and keeps extending it. Part of the
          review is checking which of these apply in your regions and which of your
          clients and SDKs already use them.

      - q: Do we need quantum hardware?
        a: >-
          No. The NIST post-quantum algorithms run on ordinary computers. The work
          is inventory, configuration, library and SDK upgrades, and testing.

      - q: We already run on AWS with you. How does this work for us?
        a: >-
          For existing clients the review is quicker because I already know the
          environment, and it can be billed separately or from retainer hours. For
          new clients it is a standalone, fixed-price engagement that starts with a
          short call.

      - q: Does this help with DORA or NIS2?
        a: >-
          It gives you the cryptographic inventory, risk ownership and migration
          plan that auditors and security reviews increasingly ask for. It is not a
          compliance certification on its own.

      - q: Who does the work?
        a: >-
          I do, directly. I am an AWS Authorized Instructor certified as AWS
          Security Specialty, Advanced Networking Specialty, Solutions Architect
          Professional and DevOps Engineer Professional, and I have designed audited
          platforms for regulated organisations on AWS.

      - q: What does it cost?
        a: >-
          The readiness review starts at €1,500, the full assessment at €5,000 and
          migration work at €12,000, excluding VAT. The exact price depends on the
          size of the environment and is fixed before we start.

  - type: contact.html
    section_id: contacts
    title: Start with a call
    watermark: PQC
    text: >-
      Tell me what runs on AWS and what data has to stay confidential for years.
      A short call is enough to say whether a review is worth doing now.
    actions:
      - title: Book a Call
        icon: fa-calendar-alt
        url: https://calendly.com/prlic/15min
      - title: ivan@prlic.io
        icon: fa-envelope
        url: mailto:ivan@prlic.io?subject=Post-quantum%20readiness%20on%20AWS
      - title: LinkedIn
        icon: fa-linkedin
        icon_type: fab
        url: https://www.linkedin.com/in/iprlic/
---
