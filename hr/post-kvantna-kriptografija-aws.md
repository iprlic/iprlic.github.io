---
layout: home
permalink: /hr/post-kvantna-kriptografija-aws/
lang: hr
ref: post-quantum
sticky_cta:
  label: Dogovorite razgovor
  url: https://calendly.com/prlic/15min
image:
  path: /assets/img/og-image.png
  width: 1200
  height: 630
locale: hr_HR
title: Spremnost za post-kvantnu kriptografiju na AWS-u
description: >-
  Pronađite gdje vaše AWS okruženje još ovisi o RSA i kriptografiji eliptičkih krivulja i prebacite ga na NIST post-kvantne standarde, uz preglede fiksne cijene od 1.500 €.

last_updated: 2026-12-04

header:
  compact: true
  title: Je li vaše AWS okruženje spremno za post-kvantnu kriptografiju?
  subtitle: Pregledi spremnosti, procjene i migracije na AWS-u
  text: >-
    Američka vlada je 2. prosinca 2026. pozvala organizacije da ubrzaju prelazak
    na NIST-ove post-kvantne standarde, a Amazon, Anthropic, Apple, Cloudflare,
    Google, Microsoft, OpenAI i Oracle podržali su to zajedničkom izjavom.
    Pronalazim gdje vaše AWS okruženje još ovisi o RSA i eliptičkim krivuljama,
    pokazujem što AWS već danas podržava i planiram migraciju tako da se odvija u
    vašem računu, pod vašim kontrolama.
  action:
    label: Što dobivate
    url: '#packages'
  proof:
    - Pregled spremnosti od 1.500 € · 1–2 dana
    - AWS Certified Security Specialty
    - Fiksna cijena, u vašem AWS računu

sections:
  - type: course-overview.html
    section_id: overview
    background_style: bg-subtle
    title: Zašto sada i što dobivate
    text: >-
      Algoritmi otporni na kvantna računala već danas rade na običnim računalima,
      a AWS ih podržava na ključnim mjestima. Većini timova nedostaje karta gdje se
      u njihovom okruženju koristi klasična kriptografija i plan kako je zamijeniti
      bez da išta prestane raditi.
    columns:
      - title: Zašto sada
        items:
          - NIST je u kolovozu 2024. objavio prve post-kvantne standarde (FIPS 203 ML-KEM, FIPS 204 ML-DSA, FIPS 205 SLH-DSA)
          - Smjernice američke vlade i zajednička izjava industrije (2. prosinca 2026.) traže ubrzanje migracije
          - Podaci presretnuti danas mogu se dešifrirati kasnije ("harvest now, decrypt later"), pa su dugoročno povjerljivi podaci najizloženiji
          - Regulirane organizacije to će morati pokazati u DORA, NIS2 i internim sigurnosnim pregledima
      - title: Što dobivate
        items:
          - Popis mjesta gdje se RSA i kriptografija eliptičkih krivulja koriste u vašem AWS okruženju i aplikacijama
          - Registar rizika poredan prema trajanju i izloženosti podataka, a ne prema imenu algoritma
          - Što AWS već podržava u vašim regijama, npr. hibridni ML-KEM TLS i ML-DSA ključeve za potpisivanje u AWS KMS-u
          - Prioritiziran plan migracije s brzim pobjedama, ovisnostima i odgovornim osobama
          - Izmjene infrastrukture kao koda i SDK-ova za dijelove koje migriramo, ako želite da ih napravim

  - type: course-overview.html
    section_id: packages
    title: Paketi
    text: >-
      Fiksni opseg i fiksna cijena. Počnite s pregledom i stanite tu, ili
      nastavite na punu procjenu i migraciju.
    facts:
      - label: Pregled spremnosti
        value: od 1.500 €
      - label: Procjena spremnosti
        value: od 5.000 €
      - label: Migracija
        value: od 12.000 €
    columns:
      - title: "Pregled spremnosti · 1–2 dana"
        items:
          - Pregled AWS arhitekture i njezinih kriptografskih ovisnosti
          - Koje se AWS post-kvantne mogućnosti već danas odnose na vas
          - Sažetak rizika i prioritizirane preporuke
          - Kratak plan s kojim možete odmah krenuti, idealno za postojeća AWS okruženja i manje sustave
      - title: "Procjena spremnosti · 1–2 tjedna"
        items:
          - Detaljan popis kriptografije u infrastrukturi i aplikacijama
          - Pregled TLS-a, PKI-ja, KMS-a, IAM-a, identiteta i mreže
          - Analiza ovisnosti o trećim stranama i SaaS-u
          - Registar rizika, ciljna arhitektura i plan migracije, uz prezentaciju upravi
      - title: "Migracija · od 2–4 tjedna"
        items:
          - Uključivanje podržanih post-kvantnih opcija (hibridni TLS, nadogradnje SDK-ova i klijenata, novi tipovi ključeva)
          - Izmjene infrastrukture kao koda i konfiguracije
          - Testiranje kompatibilnosti i performansi, nadzor i provjera
          - Operativna dokumentacija i primopredaja vašem timu

  - type: services.html
    section_id: scope
    background_style: bg-subtle
    title: Što procjena obuhvaća
    intro: >-
      Mjesta na kojima se klasična kriptografija javnog ključa obično skriva u AWS
      okruženju.
    services:
      - title: Rub mreže i promet
        icon: fa-network-wired
        text: >-
          TLS politike na CloudFrontu, load balancerima i API Gatewayu, VPN i
          IPsec, VPC povezivost i promet između servisa.
      - title: Ključevi i certifikati
        icon: fa-key
        text: >-
          AWS KMS, CloudHSM i rotacija ključeva, ACM i Private CA te interni PKI i
          certifikati izdani izvan AWS-a.
      - title: Aplikacije i identitet
        icon: fa-lock
        text: >-
          TLS biblioteke i verzije AWS SDK-ova, potpisivanje JWT tokena, SAML i
          OIDC s vanjskim pružateljima identiteta.
      - title: Lanac isporuke i podaci
        icon: fa-file-signature
        text: >-
          Potpisivanje koda, artefakata i container slika u CI/CD-u, dugoročna
          povjerljivost podataka i post-kvantni planovi vaših dobavljača.

  - type: faq.html
    section_id: faq
    title: Pitanja
    items:
      - q: Je li RSA ili kriptografija eliptičkih krivulja probijena?
        a: >-
          Nema javnih dokaza da su RSA-2048 ili uobičajene eliptičke krivulje u
          praksi probijeni, a američke agencije navele su da nedavni pomaci nisu
          neposredna ni raširena prijetnja. Problem je vrijeme: podaci snimljeni
          danas mogu se dešifrirati kasnije, a zamjena kriptografije u stvarnom
          okruženju traje godinama, pa migracija mora početi znatno prije.

      - q: Što AWS već podržava?
        a: >-
          Krajnje točke AWS KMS-a, AWS Certificate Managera i AWS Secrets Managera
          podržavaju hibridni post-kvantni TLS koji kombinira klasični ECDH s
          ML-KEM-om, a AWS KMS nudi ML-DSA ključeve za potpisivanje i ML-KEM
          ključeve. AWS objavljuje popis servisa s podrškom za post-kvantni TLS i
          stalno ga proširuje. Dio pregleda je provjera što se od toga primjenjuje u
          vašim regijama i koji vaši klijenti i SDK-ovi to već koriste.

      - q: Trebamo li kvantni hardver?
        a: >-
          Ne. NIST-ovi post-kvantni algoritmi rade na običnim računalima. Posao je
          popis, konfiguracija, nadogradnje biblioteka i SDK-ova te testiranje.

      - q: Već radimo s vama na AWS-u. Kako to izgleda za nas?
        a: >-
          Za postojeće klijente pregled je brži jer okruženje već poznajem, a može
          se naplatiti zasebno ili iz sati u okviru postojećeg ugovora. Za nove
          klijente to je samostalan angažman fiksne cijene koji počinje kratkim
          razgovorom.

      - q: Pomaže li to za DORA ili NIS2?
        a: >-
          Daje vam popis kriptografije, vlasništvo nad rizicima i plan migracije
          koje revizori i sigurnosni pregledi sve češće traže. Sam po sebi nije
          certifikat usklađenosti.

      - q: Tko radi posao?
        a: >-
          Ja, izravno. AWS Authorized Instructor sam s certifikatima AWS Security
          Specialty, Advanced Networking Specialty, Solutions Architect Professional
          i DevOps Engineer Professional, a na AWS-u sam projektirao platforme za
          regulirane organizacije koje prolaze reviziju.

      - q: Koliko to košta?
        a: >-
          Pregled spremnosti počinje od 1.500 €, puna procjena od 5.000 €, a
          migracija od 12.000 €, bez PDV-a. Točna cijena ovisi o veličini okruženja
          i dogovara se prije početka.

  - type: contact.html
    section_id: contacts
    title: Krenite razgovorom
    watermark: PQC
    text: >-
      Recite mi što radi na AWS-u i koji podaci moraju ostati povjerljivi godinama.
      Kratak razgovor dovoljan je da vidimo isplati li se pregled napraviti sada.
    actions:
      - title: Dogovorite razgovor
        icon: fa-calendar-alt
        url: https://calendly.com/prlic/15min
      - title: ivan@prlic.io
        icon: fa-envelope
        url: mailto:ivan@prlic.io?subject=Post-kvantna%20spremnost%20na%20AWS-u
      - title: LinkedIn
        icon: fa-linkedin
        icon_type: fab
        url: https://www.linkedin.com/in/iprlic/
---
