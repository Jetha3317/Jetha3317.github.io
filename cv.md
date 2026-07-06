---
layout: default
title: Curriculum Vitae

cv_info:
  - sym: "👤"
    label: Name
    value: "Jetha Ram"
  - sym: "✉"
    label: Email
    value: "[jetharam.it26@gmail.com](mailto:jetharam.it26@gmail.com)"
  - sym: "☎"
    label: Phone
    value: "+91 8890991473"
  - sym: "⌂"
    label: Location
    value: "Bikaner, Rajasthan, India"
  - sym: "🌐"
    label: Profiles
    value: "[LinkedIn](https://linkedin.com/in/jetha3317) · [GitHub](https://github.com/jetha3317)"

cv_experience:
  - dates: "May 2025 – Oct 2025"
    org: "JECRC Central Library, Jaipur"
    role: "Full Stack Developer Intern"
    detail: "Developed and maintained the official website for the 13th International Library Information Professionals Summit (ILIPS 2025). Designed scalable backend APIs, optimized database architecture, and collaborated with stakeholders to deliver a production-ready platform serving 3,339+ visitors across 43 countries."

  - dates: "Jul 2024 – Aug 2024"
    org: "Upflairs Pvt. Ltd., Jaipur"
    role: "DevOps & Cloud Intern"
    detail: "Completed intensive training in Linux, Docker, Jenkins, Kubernetes, AWS, and CI/CD while deploying containerized applications and learning modern cloud infrastructure practices."

cv_education:
  - dates: "Sep 2022 – May 2026"
    org: "JECRC Foundation, Jaipur"
    role: "Bachelor of Technology in Information Technology"
    detail: "CGPA: 7.99"

cv_projects:
  - dates: "2025"
    role: "Nextor"
    detail: "Built a role-based EdTech platform using React.js, Node.js, Express.js, MongoDB, and JWT authentication. Developed 10+ REST APIs for course management, authentication, and content delivery."

  - dates: "2025"
    role: "Nexio"
    detail: "Developed a resource-sharing platform for NGOs with secure authentication, modular backend architecture, and scalable REST APIs."

cv_leadership:
  - dates: "2022 – 2026"
    role: "Zarurat – The Help Beyond"
    detail: "Led a team of 70+ volunteers, organized educational initiatives, and coordinated social impact programs benefiting over 250 underprivileged children."

  - dates: "2022 - 2024"
    role: "JECRC Incubation Center"
    detail: "Researched emerging technologies and wrote technical and business-focused articles for institutional publications."

cv_skills:
  - category: Programming 
    items: [C++, Java, JavaScript, SQL, Python]

  - category: Frontend
    items: [React.js, HTML5, CSS3, Tailwind CSS, Bootstrap, Sass]

  - category: Backend
    items: [Node.js, Express.js, REST APIs, JWT Authentication]

  - category: Database
    items: [MongoDB, MySQL]

  - category: DevOps & Cloud
    items: [Git, Docker, Jenkins, Kubernetes, AWS]

  - category: Core CS
    items: [Data Structures & Algorithms, OOP, DBMS, Operating Systems, Computer Networks]

cv_achievements:
  - dates: "2026"
    role: "LeetCode"
    detail: "Solved 300+ Data Structures & Algorithms problems with a peak contest rating of 1399."

  - dates: "2025"
    role: "International Conference Platform"
    detail: "Successfully delivered a production-ready conference platform serving 3,339+ visitors from 43 countries."



---
<div class="pub-badges" style="margin-bottom:1.5rem;">
  <a href="/assets/files/jetha_cv.pdf" class="pub-badge pub-badge--pdf" title="Download PDF CV" target="_blank" rel="noopener noreferrer">
    <span class="pub-badge-label">&#128196; PDF</span>
    <span class="pub-badge-value">Download CV ↓</span>
  </a>
</div>

* Table of Contents
{:toc}

## Basic Information

{% include cv_info_card.html info=page.cv_info %}

## Work Experience

{% include cv_timeline.html items=page.cv_experience %}

## Education

{% include cv_timeline.html items=page.cv_education %}

## Featured Projects

{% include cv_timeline.html items=page.cv_projects %}

## Leadership & Community

{% include cv_timeline.html items=page.cv_leadership %}

## Technical Skills

{% include cv_skills.html skills=page.cv_skills %}

## Achievements

{% include cv_timeline.html items=page.cv_achievements %}