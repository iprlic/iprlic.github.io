---
layout: home
permalink: /
lang: en
ref: home
sticky_cta:
  label: Book a call
  url: https://calendly.com/prlic/15min
# Object form so jekyll-seo-tag also emits og:image:width / og:image:height,
# which stops LinkedIn and Slack reflowing the card while the image loads.
image:
  path: /assets/img/og-image.png
  width: 1200
  height: 630
locale: en_US
title: AI Advisory & Cloud Architecture
description: >-
  AI advisory and cloud architecture for regulated EU and US companies. Fixed-scope assessment, proof of value and fractional AI leadership.

header:
  title: AI and cloud systems that reach production
  subtitle: AI Advisory · Forward Deployed AI Engineer · Fractional CTO
  text: >-
    I help leadership teams work out which AI use cases are actually worth
    funding, then build the first one, on infrastructure that holds up under
    audit. Twenty years building software, ten of them on AWS, with the same
    person writing the roadmap and the code.
  action:
    label: See What You Get
    url: '#packages'
  proof:
    - Assessment · 2–3 weeks · from €10,000
    - Fee credited against the build
    - Your cloud account, EU region
    - Embedded engineer · from €6,500/mo

sections:
  - type: clients.html
    section_id: clients
    background_style: bg-subtle
    title: Who I Have Worked With
    text: >-
      Past and current clients, across public sector, automotive, travel,
      hospitality, and financial services.
    clients:
      - name: European Commission
      - name: Volvo USA
      - name: TUI Group
      - name: Ricoh
      - name: Talkdesk
      - name: Metro (Hospitality Digital)
      - name: Q.ai (Forbes)

  - type: packages.html
    section_id: packages
    title: What You Get
    text: >-
      Fixed scope, fixed price, fixed duration. Start anywhere on the ladder and
      stop after any step.
    footnote: >-
      Prices are per engagement, excluding VAT, and scale with company
      size and scope. Fixed price means that if the work runs long, that is my
      problem and not your budget's.
    packages:
      - eyebrow: Start here
        name: AI Readiness & Opportunity Assessment
        duration: 2–3 weeks
        price: from €10,000
        price_min: 10000
        featured: true
        summary: >-
          The engagement most clients start with. I interview the people who do the
          work, look at your data and infrastructure as they actually are, and come
          back with a sequenced plan you can take to both your board and your auditors.
        deliverables:
          - Prioritized use-case portfolio, with estimated cost, effort, and payback per case
          - Data and infrastructure readiness gaps, named and sequenced rather than listed
          - AI Act classification of each candidate use case and the obligations that follow
          - A build-versus-buy call for every shortlisted case, with the reasoning
          - Reference architecture for the first use case, costed at your expected volume
          - A 12-month roadmap built around decision points, not a wish list
        note: Fee credited in full against a Proof of Value build booked within 90 days.
        action:
          label: Book an intro call
          url: https://calendly.com/prlic/15min

      - eyebrow: Embedded
        name: Forward Deployed AI Engineer
        duration: Monthly, 2–5 days a week
        price: from €6,500/mo
        price_min: 6500
        featured: true
        summary: >-
          I join your team as its forward deployed AI engineer: your repositories,
          your standups, your cloud account. The first agent or workflow goes to
          production within four to six weeks, then we take the next one. Not staff
          augmentation: one senior person who owns the outcome and leaves your team
          able to run it.
        deliverables:
          - One production workflow per cycle, measured against your current baseline
          - Built in your stack and cloud account, under your security controls
          - Evaluation harness and runbook for every system that goes live
          - Claude Code conventions, skills and MCP integrations your engineers keep using
          - Pairing and handover with the people who will own each system
          - Remote by default, with on-site days when they help (kick-off, workshops)
        note: >-
          From €6,500/mo for two days a week. One-month minimum, then rolling with
          30 days' notice. Prefer a fixed scope? See Proof of Value.
        action:
          label: How it works
          url: /forward-deployed-ai-engineer/

      - eyebrow: Before you commit
        name: AI Opportunity Workshop
        duration: Half day
        price: from €1,500
        price_min: 1500
        summary: >-
          A structured working session with your leadership and operations leads.
          Often the cheapest way to find out that the thing everyone is excited
          about is not the thing worth doing first.
        deliverables:
          - Long list of candidate use cases, scored on value and feasibility
          - Written summary of the three worth pursuing, and why the rest are not
          - A clear read on whether a full assessment is warranted
        note: Remote, by video call.

      - eyebrow: The part most firms skip
        name: Proof of Value Build
        duration: 6–8 weeks
        price: from €30,000
        price_min: 30000
        summary: >-
          One use case, built and running against your real data. This is where a
          strategy engagement normally ends and where mine keeps going.
        deliverables:
          - Deployed in your own cloud account, EU region, under your IAM
          - Evaluation harness, so answer quality is measured rather than asserted
          - Running cost measured at real volume, not estimated in a spreadsheet
          - Handover documentation and a working session with the team who will own it

      - eyebrow: Ongoing
        name: Fractional AI Leadership
        duration: Monthly
        price: from €5,000/mo
        price_min: 5000
        summary: >-
          A senior technical voice in the room for companies that need AI decisions
          made well but cannot justify a full-time hire to make them.
        deliverables:
          - Standing time with your leadership team, weekly or fortnightly
          - Architecture and vendor decisions made, documented, and defensible later
          - Review of work delivered by internal teams and outside suppliers
          - Hiring input for AI and platform roles
        note: Three-month minimum, then rolling monthly with 30 days' notice.

      - eyebrow: Enablement
        name: Team Training
        duration: 1–2 days
        price: from €4,000
        price_min: 4000
        summary: >-
          Separate tracks for leadership and for engineers, built around your stack
          and your real use cases rather than a generic curriculum.
        deliverables:
          - Delivered by an AWS Authorized Instructor
          - Leadership track covering what to fund, what to refuse, and what to ask for
          - Engineering track covering RAG, evaluation, cost control, and failure modes
          - Exercises and material your team keeps afterwards
        action:
          label: See the Claude and AWS courses
          url: /training/
  - type: services.html
    section_id: services
    background_style: bg-subtle
    title: Also Available
    text: >-
      Engineering work scoped per project rather than packaged. Often follows an
      advisory engagement, but available on its own.
    services:
      - title: Cloud Architecture
        text: >-
          Architecture design across AWS, GCP, and Azure: serverless, microservices,
          Kubernetes (EKS, GKE), event-driven systems with Kafka and SQS/SNS, and API
          management with Apigee and WSO2. I apply Domain-Driven Design to decompose
          legacy monoliths into maintainable, independently deployable services.
        icon: fa-cloud
      - title: Cloud Migration
        text: >-
          Full-cycle migrations from on-prem to AWS and GCP. Past work includes a
          Magento 2 platform to Kubernetes on EKS, healthcare systems, and computer
          vision workloads. I handle architecture, risk planning, FinOps (rightsizing,
          reserved instances, cost dashboards), and delivery.
        icon: fa-cloud-upload-alt
      - title: DevOps and Platform Engineering
        text: >-
          Infrastructure as code with Terraform and Ansible, containers with Docker and
          Kubernetes, monitoring with Datadog and Prometheus, and security with AWS WAF,
          Shield, IAM and Secrets Manager. CI/CD across GitLab, GitHub Actions, Bitbucket
          and Azure DevOps, plus agentic tooling for engineering teams: Claude Code
          conventions, skills and MCP integrations. For teams that need platform capacity
          without a full-time hire.
        icon: fa-cogs
      - title: Post-Quantum Readiness on AWS
        text: >-
          Find where your AWS environment still relies on RSA and elliptic-curve
          cryptography, use what AWS already supports (hybrid ML-KEM TLS, ML-DSA keys
          in KMS) and plan the move to NIST's post-quantum standards. Fixed-price
          reviews from €1,500. [Read more](/post-quantum-aws/)
        icon: fa-lock

  - type: case-studies.html
    section_id: work
    title: Selected Work
    studies:
      - tag: Regulated Organisation · Amazon Bedrock · Claude
        featured: true
        title: Private, Auditable GenAI That Replaced Shadow AI
        body: >-
          Staff at a regulated organisation were already using AI on personal
          accounts, where nobody could see what left the building. The brief was an
          assistant good enough to replace that, under controls supervisors and
          auditors would accept. Designed and delivered a private Claude assistant
          on Amazon Bedrock inside the customer's own AWS account, for about a
          hundred non-technical users working with documents. Classified content and
          personal data are stopped or masked before they reach the model, and
          every request is on record for the auditors, not the operators.
        outcomes:
          - Data stays in the customer's own account, in the EU
          - Guardrails on classified content and personal data
          - Separate audit trail that operators cannot read
          - Cost tracked per user from day one
      - tag: Legal Tech · AWS Bedrock · Private RAG
        title: LLM Document Search Without the Data Leaving
        body: >-
          A legal technology client needed large volumes of sensitive documents made
          searchable and summarizable, with a hard constraint that nothing could be
          sent to an external service. Built a RAG knowledge base on Amazon Bedrock
          inside their own AWS environment. Lawyers ask questions in plain language
          and get sourced, referenced answers rather than a list of search hits.
        outcomes:
          - Research that took hours now takes seconds
          - Every document stayed inside the client's own AWS account
          - Answers cite their sources, which is what made legal sign off
      - tag: Consulting · Claude Code · MCP
        title: Agentic Tooling an Architecture Team Uses Every Day
        body: >-
          A team of solutions architects at an AWS partner spent days on the same
          deliverables for every customer: solution documents, proof-of-concept
          plans, statements of work and cost estimates. Designed and built a private
          Claude Code plugin marketplace for them, with skills that draft each
          document from the company's own templates, subagents that estimate cost
          and review the result, and MCP integrations with tools such as the AWS
          Pricing Calculator. Architects install it once and get the company's
          standards built into every engagement.
        outcomes:
          - Used daily by the architecture team, not a demo
          - Company templates and standards built into every document
          - Cost estimates come from the real AWS calculator, not guesses
      - tag: Healthcare · AWS · Serverless
        title: Clinical-Grade Platform, No Servers to Manage
        body: >-
          A healthcare startup needed a backend that could handle unpredictable
          clinical load and meet reliability requirements without a team to run
          infrastructure. Designed a fully serverless architecture on AWS using API
          Gateway, Lambda, the Serverless Framework, and Kafka. The company was
          subsequently acquired by Carbon Health.
        outcomes:
          - In production in weeks rather than months
          - No idle infrastructure cost between load peaks
          - Scaled through clinical demand spikes without anyone intervening
      - tag: Travel · AWS · Governance
        title: Cloud Foundation for a Global Travel Group
        body: >-
          One of the world's largest travel companies needed a cloud native
          foundation built from scratch that was production-ready and auditable from
          day one. Delivered the full stack on AWS with Terraform for infrastructure
          as code, GitLab CI/CD, Apigee for API management, and Datadog for monitoring.
        outcomes:
          - Every environment reproducible from code, with no manual state to explain
          - Full observability and alerting live from the first deployment
          - Release process auditable end to end
      - tag: Retail · AWS · Kubernetes
        title: E-Commerce Platform Migration to Kubernetes
        body: >-
          A retail client running a Magento 2 platform on ageing infrastructure needed
          a setup that could scale and was cheaper to run. Migrated to Kubernetes on
          AWS EKS using Helm for deployments, RDS for the database layer, and S3 for
          storage. The team went from manual, error-prone deployments to a fully
          repeatable, environment-consistent process.
        outcomes:
          - Scaling became automatic, with no fixed-capacity servers to size
          - Deployments became fully repeatable across all environments
          - Eliminated a whole class of incidents caused by manual release steps
      - tag: Fintech · AWS · Serverless AI
        title: AI Model Serving for an Investment Platform Under SOC 2
        body: >-
          Q.ai, the AI-powered investment platform from Forbes, needed its models in
          front of customers on infrastructure that would pass financial-grade
          scrutiny. As cloud architect and technical lead I designed serverless model
          serving on AWS Lambda, API Gateway and DynamoDB under SOC 2, with encryption,
          audit logging and strict access control built in, and spent about half my
          time in the code alongside the team.
        outcomes:
          - Model serving built to SOC 2 and financial-grade security requirements
          - Every access and change logged and auditable
          - Lower running costs and more automation than the starting setup


  # Testimonials render only once real quotes are added. Nothing is invented
  # here on purpose. Pull 2-3 from LinkedIn recommendations, keep the wording
  # verbatim, and ask permission before naming the person's employer.
  #
  # - type: testimonials.html
  #   section_id: testimonials
  #   title: What Clients Say
  #   quotes:
  #     - text: "…"
  #       name: Full Name
  #       role: Job Title, Company
  #       source: LinkedIn recommendation
  #       url: https://www.linkedin.com/in/iprlic/details/recommendations/

  - type: about.html
    section_id: who
    photo: assets/img/members/headshot_zoomed.webp
    title: One person. No handover to juniors.
    availability: Taking advisory and training engagements
    badges:
      - text: AWS Authorized Instructor
      - text: AWS, Google Cloud, Azure & Claude Certified
      - text: Toptal Expert Network
        url: https://www.toptal.com/resume/ivan-prlic
      - text: EU Entity, EU Invoicing
    text: >-
      I'm Ivan Prlić, founder of Prlić Consulting. Twenty years building
      software, ten of them on AWS, most recently AI systems that had to survive
      a compliance review before they were allowed anywhere near production.
      Most recent talk: [private Claude deployment at kAI? by Voogle 2026](/talks/).


      You deal with me directly throughout. The person on the scoping call is the
      person writing the roadmap and the person writing the code, which is the
      main practical difference between this and hiring a firm.


      Prlić Consulting d.o.o. is registered in Zagreb, Croatia. I work remotely
      across EU and US timezones and travel only to deliver on-site training.
    tech: "Anthropic Claude · Amazon Bedrock · OpenAI · SageMaker · Vertex AI · Azure OpenAI · AWS · GCP · Azure · Kubernetes · Terraform"
    languages: "English (C2, Cambridge Certified) · Croatian (Native)"
    certs_title: Certified
    certs:
      - name: AWS Authorized Instructor
        url: https://www.credly.com/badges/aa16c1eb-174e-4ba7-ad30-484fe1819135
      - name: AWS Generative AI Developer – Pro
        url: https://www.credly.com/badges/55a1a049-29af-45d6-b32b-828eda6df32e
      - name: Claude Certified Architect – Pro
        url: https://www.credly.com/badges/9bce828a-a63e-4656-bc80-3883ec84e85d
      - name: Claude Certified Developer – Pro
        url: https://www.credly.com/badges/03f25cd3-881f-4e67-a219-ca1fd7ccbdcb
      - name: AWS AI Business Strategist
        url: https://www.credly.com/badges/62f06619-579a-4900-8513-5a4b7bc7cf77
      - name: AWS ML – Specialty
        url: https://www.credly.com/badges/cfc09e60-e068-4529-be07-641bfc1c7465
      - name: AWS Security – Specialty
        url: https://www.credly.com/badges/a6a30fce-eb82-42b7-9b99-9cb2953a21f8
      - name: AWS Advanced Networking – Specialty
        url: https://www.credly.com/badges/7b170ebd-de90-4e2e-ba97-88e842e4c9aa
      - name: AWS Solutions Architect – Pro
        url: https://www.credly.com/badges/df4f87b6-f80b-4df1-bc5f-321432d3749e
      - name: AWS DevOps Engineer – Pro
        url: https://www.credly.com/badges/cd04983d-c963-4444-9f9f-2ae1eea48a8e
      - name: GCP Cloud Architect
        url: https://www.credly.com/badges/7bc57df0-240e-4578-b27a-f253b094b82d
      - name: GCP ML Engineer
        url: https://www.credly.com/badges/1eb8dfb3-6f99-4b88-bc1a-f8c6e2bbd713
      - name: GCP Data Engineer
        url: https://www.credly.com/badges/db131afb-f95b-42fe-99be-dad2e28058a1
      - name: GCP DevOps Engineer
        url: https://www.credly.com/badges/3fa939db-fdb7-4a41-ac0e-35ef9869a365
      - name: Azure Solutions Architect Expert
        url: https://learn.microsoft.com/en-us/users/ivanprli-9878/credentials/52c2b88eac40c8b9
      - name: Azure DevOps Engineer Expert
        url: https://learn.microsoft.com/en-us/users/ivanprli-9878/credentials/7b0110cf22902d3b
      - name: Azure Developer Associate
        url: https://learn.microsoft.com/en-us/users/ivanprli-9878/credentials/3f82b44ab38fd66a
      - name: PMP
        url: https://www.credly.com/badges/83b699c7-d3c0-42e7-9b2b-e32b6b3247c3
      - name: CKA
        url: https://www.credly.com/badges/6ee5df22-4b02-44b5-ac89-cada69cf2571
      - name: Google Cloud Champion Innovator

  # Every answer is sourced from Ivan's CV and existing engagements. The five
  # questions he still has to answer himself are stubbed at the bottom of this
  # block. Do not invent answers for them.
  - type: faq.html
    section_id: faq
    background_style: bg-subtle
    title: Before You Ask
    text: >-
      The questions that decide these engagements are rarely about capability.
      These are the ones procurement and legal raise.
    items:
      - q: Where does our data actually live?
        a: >-
          In your own cloud account, in an EU region, under your own IAM. I build
          inside your perimeter rather than in mine, so there is no vendor
          environment holding your data and nothing to unwind if we stop working
          together. On the legal document search system I built on Amazon Bedrock,
          no document ever left the client's own AWS account, which is what made
          it possible for their legal team to sign off.

      - q: Have you worked under formal compliance requirements before?
        a: >-
          Yes. I designed the cloud architecture for Q.ai, an AI-powered
          investment platform, under financial-grade requirements including SOC 2
          controls, encryption, and audit logging. I have built healthcare systems
          with clinical reliability requirements, delivered for the European
          Commission, and worked on enterprise systems at Volvo USA and TUI Group
          where security and governance frameworks were set by the client. I am
          used to architecture decisions having to be explainable to an auditor.

      - q: Who actually does the work?
        a: >-
          I do, all of it. The person on the intro call is the person writing the
          roadmap and the person writing the code. There is no bench, no
          handover to a delivery team, and no junior learning on your budget.
          The trade-off is honest: I am one person, so if you need ten, I am the
          wrong answer.

      - q: What does the AI Act actually require of us right now?
        a: >-
          Less than most vendors imply. Obligations for general-purpose AI models
          have applied since August 2025. The deadlines for high-risk systems were
          pushed back by the Digital Omnibus to December 2027 for Annex III and
          August 2028 for Annex I. So this is a preparation window rather than an
          emergency. The assessment classifies each of your candidate use cases
          and tells you which obligations follow, so you can plan against real
          dates instead of a sales pitch.

      - q: Can you work alongside our internal team or an existing supplier?
        a: >-
          Usually that is the arrangement. At Metro's Hospitality Digital I led
          architecture across several existing development teams, at Ricoh I
          coached an in-house team, and at TUI Group I guided their developers on
          cloud-native patterns rather than replacing them. Part of the fractional
          retainer is reviewing work delivered by internal teams and outside
          suppliers.

      - q: What happens if the assessment concludes we should not do this?
        a: >-
          Then that is the deliverable, and it is a good outcome. Finding out in
          two weeks that a use case does not pay off is worth considerably more
          than finding out after a six-figure build. I would rather write that
          than take on delivery work I do not think will hold up.

      - q: Are you an EU entity, and how does invoicing work?
        a: >-
          Prlić Consulting d.o.o. is a Croatian limited company, registered in
          Zagreb since November 2017, OIB 84570551730. EU entity, EU invoicing, EU
          data residency. I work remotely across EU and US timezones and travel
          only to deliver on-site training.

      # ==================================================================
      # STILL TO ANSWER - Ivan only. These are the questions a regulated buyer
      # asks last and that most often stall a deal. Uncomment and fill in.
      #
      #   - q: Will you sign our NDA and DPA?
      #   - q: Do you carry professional indemnity insurance?
      #   - q: Who owns the IP in what you build?
      #   - q: What are your payment terms?
      #   - q: Do any of our documents reach third-party AI services?
      # ==================================================================

  - type: contact.html
    section_id: contacts
    title: Start with a call
    watermark: LET'S TALK
    text: >-
      A short call, no charge, no deck. We work out whether there is a real
      opportunity here and whether I am the right person for it. If the answer is
      no, you will hear it on the call.
    actions:
      - title: Book a Call
        icon: fa-calendar-alt
        url: https://calendly.com/prlic/15min
      - title: ivan@prlic.io
        icon: fa-envelope
        url: mailto:ivan@prlic.io?subject=Initial contact
      - title: LinkedIn
        icon: fa-linkedin
        icon_type: fab
        url: https://www.linkedin.com/in/iprlic/
      - title: GitHub
        icon: fa-github
        icon_type: fab
        url: https://github.com/iprlic
---
