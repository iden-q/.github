<div align="center">

<img src="assets/banner.svg" alt="IdenQ. Quantum-safe security for companies and public administrations" width="100%" />

<br/>
<br/>

### Post-Quantum Cybersecurity

**Know which encryption stops being safe, and what to fix first.**
<br/>
Post-quantum security for companies and public administrations.

<br/>

[![Website](https://img.shields.io/badge/idenq.io-visit-faec52?style=for-the-badge&logo=googlechrome&logoColor=0a1a55&labelColor=0a1a55)](https://idenq.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-follow-47bfff?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjljMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjdIOS4zNTFWOWgzLjQxNHYxLjU2MWguMDQ2Yy40NzctLjkgMS42MzctMS44NSAzLjM3LTEuODUgMy42MDEgMCA0LjI2NyAyLjM3IDQuMjY3IDUuNDU1djYuMjg2ek01LjMzNyA3LjQzM2MtMS4xNDQgMC0yLjA2My0uOTI2LTIuMDYzLTIuMDY1IDAtMS4xMzguOTItMi4wNjMgMi4wNjMtMi4wNjMgMS4xNCAwIDIuMDY0LjkyNSAyLjA2NCAyLjA2MyAwIDEuMTM5LS45MjUgMi4wNjUtMi4wNjQgMi4wNjV6bTEuNzgyIDEzLjAxOUgzLjU1NVY5aDMuNTY0djExLjQ1MnpNMjIuMjI1IDBIMS43NzFDLjc5MiAwIDAgLjc3NCAwIDEuNzI5djIwLjU0MkMwIDIzLjIyNy43OTIgMjQgMS43NzEgMjRoMjAuNDUxQzIzLjIgMjQgMjQgMjMuMjI3IDI0IDIyLjI3MVYxLjcyOUMyNCAuNzc0IDIzLjIgMCAyMi4yMjUgMHoiLz48L3N2Zz4=&labelColor=0a1a55)](https://www.linkedin.com/company/iden-q)
[![Post-Quantum](https://img.shields.io/badge/NIST_PQC-ML--KEM_·_ML--DSA-863bff?style=for-the-badge&labelColor=0a1a55)](https://csrc.nist.gov/projects/post-quantum-cryptography)
[![Made in Spain](https://img.shields.io/badge/made_in-Spain_🇪🇸-f8fafc?style=for-the-badge&labelColor=0a1a55)](https://idenq.io/)

</div>

---

## ⚛️ Who we are

**IdenQ** is a post-quantum security company from Spain. We help organisations find the encryption they use, decide what to replace first and keep the evidence that auditors and regulators (DORA, ENS, NIS2) ask for.

Our thesis is simple:

> Data encrypted today with classical public-key algorithms can be **harvested now and decrypted later**, once a cryptographically relevant quantum computer exists. Data that must stay secret for years needs quantum-safe protection *before* that day.

We build on NIST's finalised standards (FIPS 203, 204 and 205).

## 🔐 What we build

| | |
|---|---|
| 🔎 **[Quantum Scanner](https://idenq.io/quantum-scanner/)** | Finds quantum-vulnerable cryptography in domains, certificates, keys and code, and scores every finding. Free in the browser, and also as a [command-line tool](https://github.com/iden-q/iden-q-scanner-cli) for CI pipelines. |
| 🖥️ **[Quantum SOC](https://idenq.io/quantum-soc/)** | One console for the whole organisation: assets, findings, security events and an exportable cryptographic inventory for auditors. |
| 🛡️ **QArmor** | An optional module that adds a post-quantum layer in front of connections that cannot be updated yet. |
| 👪 **[Quantum Safehold](https://idenq.io/safehold/)** | For families: a zero-knowledge vault for keys, will and documents, with inheritance and anti-coercion protection. |

Free guides: [cryptographic inventory](https://idenq.io/guides/cryptographic-inventory), [DORA](https://idenq.io/guides/dora-cryptography), [ENS](https://idenq.io/guides/ens-post-quantum), [NIS2](https://idenq.io/guides/nis2-cryptography) and [moving from RSA to ML-KEM](https://idenq.io/guides/rsa-to-ml-kem).

## 🌍 What we're bringing to open source

Post-quantum migration is too big a problem for closed doors. The whole industry has to re-key the internet in the next decade, and that only works in the open. As we grow, we're committing to publish and maintain open tooling in the field we work in:

- 🔎 **Quantum-readiness scanning**: tools that audit codebases and dependencies for quantum-vulnerable cryptography (RSA, ECDSA, static DH…) and map a migration path to PQC.
- 🧩 **Hybrid-crypto building blocks**: practical, well-documented reference implementations for combining classical and post-quantum schemes (KEMs, signatures, envelope formats) without foot-guns.
- 🕵️ **Zero-knowledge identity patterns**: proving *who you are* without revealing *what you are*: ZK-based verification flows for sensitive identity data.
- 📚 **Knowledge base**: engineer-friendly guides on PQC standards (FIPS 203/204/205), harvest-now-decrypt-later threat modeling, and crypto-agility, in English and Spanish.

Our open source principles:

- **Security by transparency**: cryptography you can't inspect is cryptography you can't trust.
- **Standards first**: we build on NIST PQC standards and open formats, not proprietary lock-in.
- **Docs are part of the product**: every project ships with threat models and honest limitations.

## 🧰 Technology we work with

<div align="center">

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![AWS](assets/badge-aws.svg)
&nbsp;·&nbsp;
![ML-KEM](https://img.shields.io/badge/ML--KEM-FIPS_203-863bff?style=flat-square&labelColor=0a1a55)
![ML-DSA](https://img.shields.io/badge/ML--DSA-FIPS_204-47bfff?style=flat-square&labelColor=0a1a55)
![ZKP](https://img.shields.io/badge/Zero--Knowledge_Proofs-faec52?style=flat-square&labelColor=0a1a55)
![AES-256](https://img.shields.io/badge/AES--256-hybrid_mode-47bfff?style=flat-square&labelColor=0a1a55)

</div>

## 📊 Coding activity

Time invested in building our quantum-safe stack, tracked with [WakaTime](https://wakatime.com/):

[![wakatime](https://wakatime.com/badge/user/ba59fa6c-905e-4fed-8cda-c52aa970baee/project/6534d832-322f-4577-a675-28cccae34a3d.svg)](https://wakatime.com/badge/user/ba59fa6c-905e-4fed-8cda-c52aa970baee/project/6534d832-322f-4577-a675-28cccae34a3d)
[![wakatime](https://wakatime.com/badge/user/ba59fa6c-905e-4fed-8cda-c52aa970baee/project/cd537a70-d7b1-43d9-a957-bfc53f02f17f.svg)](https://wakatime.com/badge/user/ba59fa6c-905e-4fed-8cda-c52aa970baee/project/cd537a70-d7b1-43d9-a957-bfc53f02f17f)
[![wakatime](https://wakatime.com/badge/user/ba59fa6c-905e-4fed-8cda-c52aa970baee/project/d1590f69-1d7e-4fbd-a243-daed658c0f49.svg)](https://wakatime.com/badge/user/ba59fa6c-905e-4fed-8cda-c52aa970baee/project/d1590f69-1d7e-4fbd-a243-daed658c0f49)
[![wakatime](https://wakatime.com/badge/user/ba59fa6c-905e-4fed-8cda-c52aa970baee/project/87cecdff-324f-4419-8979-6471d8b565f6.svg)](https://wakatime.com/badge/user/ba59fa6c-905e-4fed-8cda-c52aa970baee/project/87cecdff-324f-4419-8979-6471d8b565f6)
[![wakatime](https://wakatime.com/badge/user/ba59fa6c-905e-4fed-8cda-c52aa970baee/project/92231ad5-8a24-4043-8da0-5028322771a6.svg)](https://wakatime.com/badge/user/ba59fa6c-905e-4fed-8cda-c52aa970baee/project/92231ad5-8a24-4043-8da0-5028322771a6)
[![wakatime](https://wakatime.com/badge/user/ba59fa6c-905e-4fed-8cda-c52aa970baee/project/fc19b59c-bf5b-4505-be07-ef8bbc4dd248.svg)](https://wakatime.com/badge/user/ba59fa6c-905e-4fed-8cda-c52aa970baee/project/fc19b59c-bf5b-4505-be07-ef8bbc4dd248)
[![wakatime](https://wakatime.com/badge/user/ba59fa6c-905e-4fed-8cda-c52aa970baee/project/41cb6cb4-19a1-4f97-8359-af2f53c8ac31.svg)](https://wakatime.com/badge/user/ba59fa6c-905e-4fed-8cda-c52aa970baee/project/41cb6cb4-19a1-4f97-8359-af2f53c8ac31)
[![wakatime](https://wakatime.com/badge/user/ba59fa6c-905e-4fed-8cda-c52aa970baee/project/469e04f7-56c8-451b-94d8-61006a8f0aaf.svg)](https://wakatime.com/badge/user/ba59fa6c-905e-4fed-8cda-c52aa970baee/project/469e04f7-56c8-451b-94d8-61006a8f0aaf)

## 🤝 Get involved

We're just getting started in the open, and we'd love company on the way:

- ⭐ **Watch this org** to catch our public releases.
- 🐛 **Open issues** on any public repo: bug reports, threat-model questions, and "have you considered…" are all welcome.
- 🔬 **Security researchers**: found something? Tell us privately first at [idenq.io](https://idenq.io/) and we'll credit you. Responsible disclosure always.
- 💬 **Talk PQC with us**: if you're migrating a system to post-quantum crypto and hit a wall, open a discussion. Sharing the scar tissue is the point.

## 📫 Connect

<div align="center">

🌐 [idenq.io](https://idenq.io/) &nbsp;·&nbsp; 💼 [LinkedIn](https://www.linkedin.com/company/iden-q) &nbsp;·&nbsp; 📍 Spain

<br/>

<img src="assets/icon.svg" alt="IdenQ" width="26" />

<sub><b>IdenQ</b> Quantum-safe security for companies and public administrations.</sub>

</div>
