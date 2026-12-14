---
# Display name
title: Roberta De Viti

# Username (this should match the folder name)
authors:
- admin

# Is this the primary user of the site?
superuser: true

# Role/position
role: PhD Candidate

# Organizations/Affiliations
organizations:
- name: Max Planck Institute for Software Systems (MPI-SWS)
  url: "https://www.mpi-sws.org"
- name: Saarland University (UdS)
  url: "https://www.uni-saarland.de"

# Short bio (displayed in user profile at end of posts)
bio: PhD candidate at MPI-SWS and Saarland University, working on secure distributed systems.

interests:
- Distributed Systems
- Cloud Security
- Confidential Computing
- Embedding Vector Search
- Applied Cryptography
- Multi-Party Computation
- Mobile Systems
- Security and Privacy

education:
  courses:
  - course: PhD Candidate in Computer Science
    institution: MPI-SWS and UdS
    year: expected 2027
  - course: M.S. in Computer Engineering (Summa Cum Laude)
    institution: Università degli Studi di Napoli Federico II
    year: 2017
  - course: B.S. in Computer Engineering (Summa Cum Laude)
    institution: Università degli Studi di Napoli Federico II
    year: 2013

# Social/Academic Networking
# For available icons, see: https://sourcethemes.com/academic/docs/page-builder/#icons
#   For an email link, use "fas" icon pack, "envelope" icon, and a link in the
#   form "mailto:your-email@example.com" or "#contact" for contact widget.
social:
- icon: envelope
  icon_pack: fas
  link: 'mailto:rdeviti@mpi-sws.org'
- icon: github
  icon_pack: fab
  link: https://github.com/rdeviti
- icon: linkedin
  icon_pack: fab
  link: https://www.linkedin.com/in/roberta-de-viti
- icon: google-scholar
  icon_pack: ai
  link: https://scholar.google.com/citations?user=FcVJvaEAAAAJ
- icon: dblp
  icon_pack: ai
  link: https://dblp.org/pid/243/0062.html
- icon: orcid
  icon_pack: ai
  link: https://orcid.org/0009-0004-2596-5447
# Link to a PDF of your resume/CV from the About widget.
# To enable, copy your resume/CV to `static/files/cv.pdf` and uncomment the lines below.
# - icon: cv
#   icon_pack: ai
#   link: files/cv.pdf

# Enter email to display Gravatar (if Gravatar enabled in Config)
email: ""

# Organizational groups that you belong to (for People widget)
#   Set this to `[]` or comment out if you are not using People widget.
# user_groups:
# - Researchers
# - Visitors
---

<div style="text-align: justify;">

I'm a PhD candidate at the Max Planck Institute for Software Systems (<a href="https://www.mpi-sws.org">MPI-SWS</a>) and Saarland University (UdS), in Germany.

I work in the Distributed Systems and Security & Privacy groups, where I am co-advised by <a href="https://people.mpi-sws.org/~druschel/">Peter Druschel</a> and <a href="https://people.mpi-sws.org/~dg/">Deepak Garg</a>. I am broadly interested in designing, building, and analyzing <b>secure</b> and <b>privacy-preserving distributed systems</b>. In particular, I am studying cryptographic techniques that run computation on sensitive private data; my research focus is to apply these techniques to real-world <b>large-scale</b> systems, and to explore the consequent trade-offs between security, efficiency, and functionality.

In 2025, I was a Student Researcher at <b>Google Zürich</b>, where I worked on large-scale <b>vector search</b> and co-authored a <a href="https://doi.org/10.1145/3805712.3809894">SIGIR '26 short paper</a> on evaluating retrieval quality.

At MPI-SWS, I built <a href="https://www.usenix.org/conference/usenixsecurity25/presentation/de-viti">CoVault</a>, a secure analytics platform. This platform is <i>secure</i> under a strong threat model without relying on a single root of trust: it isolates each <b>Multi-Party Computation (MPC)</b> party in a <b>Trusted Execution Environment (TEE)</b> from a different hardware vendor, so the parties can be colocated securely and, in turn, scale to the resources of a datacenter. This platform also allows data sources to a priori restrict the use of their sensitive data to a pre-defined set of queries, run by specific analysts, and for a limited period. More recently, I've built an end-to-end system for secure, multi-source <b>similarity search</b>, covering index construction, search, and maintenance in MPC.

Previously, I explored different areas such as network side channels and secure mobile systems: I worked on <a href="https://www.usenix.org/system/files/sec22-mehta.pdf">Pacer</a>, a project aimed at ensuring data privacy in cloud services against <b>network side-channel</b> leaks, and <a href="https://dl.acm.org/doi/pdf/10.1145/3307334.3326101">enClosure</a>, a project on secure and private communication enabled by chains of <b>mobile encounters</b>.

Besides research, I'm quite enthusiastic about a bunch of things: traveling, cinema, books, comics, guitar, food, complaining, and complaining about food -- especially if claimed to be Italian.
</div>
