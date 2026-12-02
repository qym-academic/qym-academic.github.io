---
layout: about
title: 首页
permalink: /
subtitle: 亚波长电磁学、微纳光子学、电磁超构器件

selected_papers: false
social: false

announcements:
  enabled: false
  scrollable: false
  limit: 3

latest_posts:
  enabled: false
  scrollable: false
  limit: 3
---

<style>
  #search-toggle .nav-link {
    font-size: 0;
  }

  #search-toggle .nav-link i {
    font-size: 1rem;
  }

  .home-bio-grid {
    display: grid;
    grid-template-columns: minmax(220px, 280px) minmax(0, 1fr);
    gap: 2.25rem;
    align-items: start;
    margin-bottom: 2rem;
  }

  .home-bio-profile img {
    display: block;
    width: 100%;
    height: auto;
    border-radius: 0.5rem;
    box-shadow: 0 0.25rem 0.75rem rgba(0, 0, 0, 0.16);
  }

  .home-bio-profile {
    width: 240px;
    justify-self: center;
  }

  .home-bio-links {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.35rem;
    margin-top: 1rem;
    text-align: center;
  }

  .home-bio-links a {
    display: inline-flex;
    align-items: center;
    gap: 0.2rem;
  }

  .home-bio-copy p:first-child {
    margin-top: 0;
  }

  .home-bio-copy {
    text-align: justify;
    text-justify: inter-ideograph;
  }

  .home-details-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 3rem;
    align-items: start;
  }

  .home-details-grid h2 {
    margin-top: 0;
  }

  @media (max-width: 575.98px) {
    .home-bio-grid {
      grid-template-columns: 1fr;
      gap: 1.5rem;
    }

    .home-bio-profile {
      width: min(100%, 240px);
      margin: 0 auto;
    }

    .home-details-grid {
      grid-template-columns: 1fr;
      gap: 1.5rem;
    }
  }
</style>

<img src="{{ '/assets/img/qymgroup/research-banner-20260906.png' | relative_url }}" alt="亚波长电磁学研究示意图" style="display: block; clear: both; width: 100%; aspect-ratio: 3.45 / 1; object-fit: cover; object-position: center 55%; border-radius: 0.5rem; margin-bottom: 1.5rem;">

## 个人简介

<div class="home-bio-grid">
  <div class="home-bio-profile">
    <img src="{{ '/assets/img/qymgroup/yeming-qing.png' | relative_url }}" alt="庆业明个人照片">
    <div class="home-bio-links">
      <a href="https://scholar.google.com/citations?user=1UvIUrEAAAAJ&hl=en&oi=ao" target="_blank" rel="noopener noreferrer"><i class="ai ai-google-scholar" aria-hidden="true"></i>Google Scholar</a>
      <a href="https://orcid.org/0000-0002-5472-8836" target="_blank" rel="noopener noreferrer"><i class="ai ai-orcid" aria-hidden="true"></i>ORCID</a>
      <a href="https://www.researchgate.net/profile/Ye_Ming_Qing2" target="_blank" rel="noopener noreferrer"><i class="ai ai-researchgate" aria-hidden="true"></i>ResearchGate</a>
      <a href="mailto:ymqing@njupt.edu.cn"><i class="fa-solid fa-envelope" aria-hidden="true"></i>ymqing@njupt.edu.cn</a>
    </div>
  </div>
  <div class="home-bio-copy">
    <p>庆业明，副教授、硕士生导师，日本学振研究员，江苏省科协青托人才，南京邮电大学创新拔尖人才，博士毕业于东南大学（毫米波国重实验室）；主要从事可调超构器件、亚波长电磁学、微纳光学领域的研究工作。</p>
    <p>迄今，以一作或通讯发表 50 余篇学术论文，含 <em>Advanced Composites and Hybrid Materials</em>、<em>Laser & Photonics Reviews</em>、<em>Carbon</em>、<em>Materials Today Physics</em>、<em>ACS Photonics</em>、<em>Nanophotonics</em>、<em>Journal of Materials Chemistry A</em>、<em>International Communications in Heat and Mass Transfer</em>、<em>Applied Thermal Engineering</em>、<em>Optics Letters</em>、<em>Optics Express</em>、<em>Applied Physics Letters</em>、<em>Physical Review A</em> 等国际知名期刊；研究成果被引 {{ site.data.citations.metadata.citedby_display | default: "1,800" }} 次，H-index 为 {{ site.data.citations.metadata.hindex | default: 25 }}，且多篇论文被选为封面论文、期刊亮点论文和高被引论文。</p>
    <p>系《Photonics》《Optics and Photonics Research》青年编委，中国光学学会会员、中国物理学会会员、美国光学学会会员、国际光学工程学会会员；长期担任 <em>Light: Science & Applications</em>、<em>Laser & Photonics Reviews</em>、<em>Advanced Functional Materials</em>、<em>ACS Photonics</em>、<em>Nanophotonics</em>、<em>Photonics Research</em>、<em>Applied Physics Letters</em>、<em>Optics Letters</em>、<em>Optics Express</em> 等数十本知名期刊审稿人。</p>
  </div>
</div>

<div class="home-details-grid">
  <section>
    <h2>科研项目</h2>
    <ul>
      <li>国家自然科学基金青年项目（主持）</li>
      <li>日本学振外籍研究员（主持）</li>
      <li>江苏省科协青年托举人才项目（主持）</li>
      <li>江苏省教育厅面上项目（主持）</li>
      <li>国重实验室开放课题（主持）</li>
    </ul>
  </section>
  <section>
    <h2>荣誉与奖励</h2>
    <ul>
      <li>日本学振研究员（2025）</li>
      <li>《Photonics》青年编委（2026）</li>
      <li>《Optics and Photonics Research》青年编委（2026）</li>
      <li>Best Oral Presentation Award（2026）</li>
      <li>Wiley中国高贡献作者奖（2026 Q2）</li>
      <li>World's Top 2% Scientists, Elsevier & Stanford University（2025 & 2026）</li>
      <li>江苏省科协青年托举人才（2024）</li>
      <li>南京邮电大学华礼创新拔尖人才（2025）</li>
      <li>英国物理学会高被引论文奖（1/4）（2021 & 2022）</li>
      <li>研究生国家奖学金（2017 & 2020）</li>
      <li>东南大学优秀毕业生（2022）</li>
      <li>合肥工业大学优秀毕业生（2018）</li>
    </ul>
  </section>
</div>
