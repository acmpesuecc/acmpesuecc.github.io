---
title: 'radFS: In-memory FUSE filesystem built using adaptive radix trees'
description: 'In-memory FUSE filesystem built using adaptive radix trees'
collections: [aiep-2026]
authors: ['Pranav V Bhat', 'Saijyoti Panda', 'Vinaayak G Dasika']
date: '2026-01-03'
layout: aiep-project
customFields:
  - member: 'Angelo Arakal'
  - member: 'Bhuvigna Reddy A T'
  - member: 'M C Nirmal Kumar'
  - member: 'Saankhya Srikanth'
---

Prioritizing memory density over raw speed, radFS challenges the team to build a space-efficient filesystem using FUSE and Go. By using Adaptive Radix Trees (ART) instead of B-Trees as the main storage data structure, the team aims to try and solve the problem of worst-case space consumption while exploring the safety and flexibility of userspace development.
