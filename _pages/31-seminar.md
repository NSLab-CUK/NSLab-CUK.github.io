---
layout: page
title: NS-CUK Weekly Seminar
permalink: /seminar/
image: CUK_4Seasons.jpg
description: Archive of papers reviewed by members of the Network Science Lab at the Catholic University of Korea as part of the NS-CUK Weekly Seminar series
last_modified_at: 2025-04-02 15:30:00 +0900
---

<!-- ![image](https://github.com/NSLab-CUK/NSLab-CUK.github.io/assets/100113405/96ea07b1-9117-4436-9e78-5f554d6629a4) -->



This page is an archive for papers reviewed by members of the Network Science Lab, along with corresponding presentation materials, as part of the NS-CUK Weekly Seminar series. Launched in Fall 2022, this seminar series is intended to be a platform for the members of the Network Science Lab at the Catholic University of Korea to exchange insights and understanding of state-of-the-art AI methodologies and models for graph mining.

***

##### [This Year](https://nslab-cuk.github.io/seminar/)

##### Previous Years
* [2026](https://nslab-cuk.github.io/seminar/2026/)
* [2025](https://nslab-cuk.github.io/seminar/2025/)
* [2024](https://nslab-cuk.github.io/seminar/2024/)
* [2023](https://nslab-cuk.github.io/seminar/2023/)
* [2022](https://nslab-cuk.github.io/seminar/2022/)

***
### 2027
***
#### Jan 04th, 2027
{:.no_toc}

<details markdown="1">
  <summary>T.B.T. Do, Review on "S3GNN: Efficient Global Mixing and Local Message Passing for Long-Range Graph Learning", ICML 2026</summary>
  <p align="center"><iframe src="https://docs.google.com/presentation/d/e/2PACX-1vTX8cQ2G7iuq_rSCxvrACP19xzr1APsnzwgDLSbyLG_HMTmlxb8_qqdZTgvGLzzaw/pubembed?start=false&loop=false&delayms=3000" width="90%" height="485" frameborder="0" marginwidth="0" marginheight="0" scrolling="no"
style="border:1px solid #CCC; border-width:1px; margin-bottom:5px; max-width: 100%;" allowfullscreen></iframe></p>
</details>

<details markdown="1">
  <summary>H.T. Ho, Review on "Return of ChebNet: Understanding and Improving an Overlooked GNN on Long Range Tasks", NeurIPS 2025</summary>
  <p align="center"><iframe src="https://docs.google.com/presentation/d/e/2PACX-1vQBhmC0S3iwGx-nIcsilpLLRoDKoHbKiggolehYJi9g4QKLPzf_Mk3i-E8Ifi-S1A/pubembed?start=false&loop=false&delayms=3000" width="90%" height="485" frameborder="0" marginwidth="0" marginheight="0" scrolling="no"
style="border:1px solid #CCC; border-width:1px; margin-bottom:5px; max-width: 100%;" allowfullscreen></iframe></p>
</details>

<details markdown="1">
  <summary>J.M. Kim, Review on "On Vanishing Gradients, Over-Smoothing, and Over-Squashing in GNNs: Bridging Recurrent and Graph Learning", NeurIPS 2025</summary>
  <p align="center"><iframe src="https://docs.google.com/presentation/d/e/2PACX-1vSeJSoKH06KG7AyericGnSSJHRtIu8JtERN86G4VvQLv-x0kRzqAgXOOObuGTJ6lA/pubembed?start=false&loop=false&delayms=3000" width="90%" height="485" frameborder="0" marginwidth="0" marginheight="0" scrolling="no"
style="border:1px solid #CCC; border-width:1px; margin-bottom:5px; max-width: 100%;" allowfullscreen></iframe></p>
</details>








<script>
document.addEventListener("DOMContentLoaded", function() {
  // 모든 details 요소를 선택
  const detailsElements = document.querySelectorAll('details');

  detailsElements.forEach(details => {
    // 각 details 안의 iframe 찾기
    const iframe = details.querySelector('iframe');
    
    if (iframe) {
      // 원본 iframe의 src를 data-src 속성으로 저장
      iframe.setAttribute('data-src', iframe.src);
      iframe.src = ''; // iframe src 비워 로드 방지
    }

    // details가 열리고 닫힐 때 처리
    details.addEventListener('toggle', function() {
      const iframe = details.querySelector('iframe');
      if (!iframe) return;

      if (details.open) {
        // 열렸을 때 원래 주소를 iframe에 설정하여 로딩
        iframe.src = iframe.getAttribute('data-src');
      } else {
        // 닫혔을 때 src를 비워 iframe 로드 취소
        iframe.src = '';
      }
    });
  });
});
</script>
