---
layout: folio
show_news: false
permalink: /
excerpt: "Yuxuan Ma’s research in speech and auditory signal processing, auditory attention decoding, speech separation, denoising, and target speaker extraction."
redirect_from:
  - /about/
  - /about.html
---

<section class="chapter" id="about-me">
  <aside class="profile">
    <img src="{{ site.author.avatar }}" alt="{{ site.author.name }}" width="940" height="939">
    <div class="links">
      <a href="mailto:{{ site.author.email }}"><span lang="en">Email</span><span lang="zh">邮箱</span></a>
      <a href="{{ site.author.googlescholar | escape }}">Google Scholar</a>
      <a href="{{ site.author.alphaxiv }}">alphaXiv</a>
      <a href="https://www.linkedin.com/in/{{ site.author.linkedin }}">LinkedIn</a>
    </div>
  </aside>

<div class="essay" lang="en" markdown="1">
I will join the SUSTech Audio Intelligence Lab (SAIL) as a Ph.D. student, under the supervision of Prof. [Zhong-Qiu Wang](https://zqwang7.github.io/).
My doctoral research will focus on speech processing in cocktail-party scenarios.

Previously, I was a Master’s student at the Technical University of Denmark, majoring in Electrical Engineering.
During my M.Sc. studies, I was jointly supervised by Prof. [Jinqiu Sang](https://people.ucas.ac.cn/~0047330) from ECNU and Prof. [Jens Hjortkjær](https://orbit.dtu.dk/en/persons/jens-hjortkj%C3%A6r/) from DTU.

My research interests lie in speech and auditory signal processing, with a particular focus on the Cocktail-Party Problem, including auditory attention decoding, speech separation, denoising, and target speaker extraction. I am also interested in extending these directions toward SpeechLLMs.

I am broadly interested in audio signal processing, including perceptual and data-driven models for automotive audio systems. This interest is motivated by my long-standing passion for music. I welcome academic and industrial collaborations via [email](mailto:{{ site.author.email }}).
</div>

<div class="essay" lang="zh" markdown="1">
我即将加入南方科技大学音频智能实验室（SAIL），在 [Zhong-Qiu Wang](https://zqwang7.github.io/) 教授的指导下攻读博士学位，研究鸡尾酒会场景中的语音处理。

此前，我在丹麦技术大学（DTU）攻读电气工程硕士学位，由华东师范大学的 [Jinqiu Sang](https://people.ucas.ac.cn/~0047330) 教授和丹麦技术大学的 [Jens Hjortkjær](https://orbit.dtu.dk/en/persons/jens-hjortkj%C3%A6r/) 教授共同指导。

我的研究方向是语音与听觉信号处理，尤其关注鸡尾酒会问题，涉及听觉注意力解码、语音分离、降噪和目标说话人提取。我也希望将这些研究拓展到语音大语言模型（SpeechLLMs）。

出于对音乐的长期热爱，我也关注更广泛的音频信号处理问题，包括用于车载音响系统的听觉感知模型和数据驱动模型。欢迎通过[邮件](mailto:{{ site.author.email }})联系我，探讨学术或产业合作。
</div>
</section>

{% if page.show_news %}
<section class="chapter" id="-news">
  <h2><span lang="en">News</span><span lang="zh">近况</span></h2>
  <dl class="timeline">
    <dt>2026.03</dt>
    <dd>
      <span lang="en">Starting as a Research Associate at Southern University of Science and Technology (SUSTech), Audio Intelligence Lab (SAIL).</span>
      <span lang="zh">加入南方科技大学（SUSTech）音频智能实验室（SAIL），担任研究助理。</span>
    </dd>
    <dt>2026.02</dt>
    <dd><span lang="en">Two papers accepted by ICASSP 2026.</span><span lang="zh">两篇论文被 ICASSP 2026 接收。</span></dd>
    <dt>2025.04</dt>
    <dd>
      <span lang="en">Started an audio algorithm research internship at GoerDynamics – Dynaudio Lab.</span>
      <span lang="zh">在 GoerDynamics – Dynaudio Lab 开始音频算法研究实习。</span>
    </dd>
    <dt>2025.04</dt>
    <dd><span lang="en">One paper accepted by ICIC 2025.</span><span lang="zh">一篇论文被 ICIC 2025 接收。</span></dd>
    <dt>2023.09</dt>
    <dd>
      <span lang="en">Started my Master’s degree at Technical University of Denmark.</span>
      <span lang="zh">进入丹麦技术大学攻读硕士学位。</span>
    </dd>
  </dl>
</section>
{% endif %}

<section class="chapter" id="-publications">
  <h2><span lang="en">Publications</span><span lang="zh">论文</span></h2>
  <ul class="papers">
    <li>
      <h3>Efficient and Reliable Sound Bubble Extraction for Hearables
        <span class="paper-links">
          <a href="https://arxiv.org/abs/2611.38867">arXiv</a>
          <a href="https://heshulin.github.io/rc-tf-skimnet-demo/">
            <svg aria-hidden="true" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
              <path d="M3 16v-4a9 9 0 0 1 18 0v4M3 13h4v8H6a3 3 0 0 1-3-3zm18 0h-4v8h1a3 3 0 0 0 3-3z"/>
            </svg>Demo</a>
        </span>
      </h3>
      <p class="authors"><span>Shulin He</span>, <span>Tongtao Ling</span>, <span>Pengjie Shen</span>, <strong>Yuxuan Ma</strong>, <span>Yue Qiao</span>, <span>Fan Fan</span>, <span>Zhong-Qiu Wang</span></p>
      <p class="venue">arXiv 2026</p>
    </li>
    <li>
      <h3>Ear-Acoustic Authentication: Binaural Robustness Against Playback Attacks
        <a class="paper-links" href="https://doi.org/10.1007/978-981-92-6834-4_18" aria-label="DOI for Ear-Acoustic Authentication">DOI</a>
      </h3>
      <p class="authors"><span>Tongxi Chen</span>, <span>Yanyu Lu</span>, <strong>Yuxuan Ma</strong>, <span>Weizhi Meng</span>, <span>Wenjuan Li</span></p>
      <p class="venue">ICICS 2026</p>
    </li>
    <li>
      <h3>Multi-Scale Physiologically-Motivated Alignment for Auditory Attention Decoding
        <a class="paper-links" href="https://doi.org/10.1109/ICASSP55912.2026.11462957" aria-label="DOI for Multi-Scale Physiologically-Motivated Alignment">DOI</a>
      </h3>
      <p class="authors"><strong>Yuxuan Ma</strong>, <span>Xiaoke Yang</span>, <span>Tongxi Chen</span>, <span>Jun Xue</span>, <span>Jinqiu Sang</span></p>
      <p class="venue">ICASSP 2026</p>
    </li>
    <li>
      <h3>Blink-Based Biometric Identification Using Wearable EEG Under Fatigue and Effort Variations
        <a class="paper-links" href="https://doi.org/10.1109/ICASSP55912.2026.11463363" aria-label="DOI for Blink-Based Biometric Identification">DOI</a>
      </h3>
      <p class="authors"><span>Tongxi Chen</span>, <strong>Yuxuan Ma</strong>, <span>Yanyu Lu</span>, <span>Chuanrui Cui</span>, <span>Weizhi Meng</span></p>
      <p class="venue">ICASSP 2026</p>
    </li>
    <li>
      <h3>HERMES: Heterogeneous Mixture of Experts Based on Segments for Auditory Attention Decoding
        <a class="paper-links" href="https://doi.org/10.1007/978-981-95-0027-7_16" aria-label="DOI for HERMES">DOI</a>
      </h3>
      <p class="authors"><strong>Yuxuan Ma</strong>, <span>Jun Xue</span>, <span>Jinqiu Sang</span></p>
      <p class="venue">ICIC 2025</p>
    </li>
  </ul>
</section>

<section class="chapter" id="-internships">
  <h2><span lang="en">Internships</span><span lang="zh">实习经历</span></h2>
  <div>
    <p class="meta">2025.04 – 2025.07</p>
    <h3><a href="https://www.goerdynamics.com/">GoerDynamics-Dynaudio Lab</a></h3>
    <p lang="en">Audio algorithm research, China. During my internship, I worked on end-to-end parametric equalizer prediction models for automotive audio systems, aiming to simplify and automate the manual sound tuning process. This work was carried out under the supervision of Technical Lead <a href="https://linkedin.com/in/jörg-lichtenstein-耀歌-b1a655187">Jörg Lichtenstein</a>.</p>
    <p lang="zh">在中国从事音频算法研究。在技术负责人 <a href="https://linkedin.com/in/jörg-lichtenstein-耀歌-b1a655187">Jörg Lichtenstein</a> 的指导下，我研究了用于车载音响系统的端到端参数均衡器预测模型，目标是简化手动调音过程并实现自动化。</p>
  </div>
</section>

<section class="chapter" id="-education">
  <h2 id="-educations"><span lang="en">Education</span><span lang="zh">教育经历</span></h2>
  <dl class="timeline degrees">
    <dt>2026 –</dt>
    <dd>
      <span lang="en">Ph.D. in Computer Science, Southern University of Science and Technology, Shenzhen, China.</span>
      <span lang="zh">计算机科学博士，南方科技大学，中国深圳。</span>
    </dd>
    <dt>2023.09 – 2025.12</dt>
    <dd>
      <span lang="en">M.Sc. in Electrical Engineering, Technical University of Denmark, Lyngby, Denmark.</span>
      <span lang="zh">电气工程硕士，丹麦技术大学，丹麦灵比。</span>
    </dd>
    <dt>2024.09 – 2025.01</dt>
    <dd>
      <span lang="en">M.Sc. Exchange, The Hong Kong University of Science and Technology, Hong Kong, China.</span>
      <span lang="zh">硕士交换生，香港科技大学，中国香港。</span>
    </dd>
    <dt>2019.09 – 2023.06</dt>
    <dd>
      <span lang="en">B.Eng. in Electronic Information Engineering, Chongqing University of Posts and Telecommunications, Chongqing, China.</span>
      <span lang="zh">电子信息工程学士，重庆邮电大学，中国重庆。</span>
    </dd>
  </dl>
</section>

<section class="chapter" id="-honors-and-awards">
  <h2><span lang="en">Honors and Awards</span><span lang="zh">荣誉与奖励</span></h2>
  <dl class="timeline">
    <dt>2023</dt>
    <dd><span lang="en">Outstanding Graduate</span><span lang="zh">优秀毕业生</span></dd>
    <dt>2020–2022</dt>
    <dd><span lang="en">Academic Scholarship</span><span lang="zh">学业奖学金</span></dd>
    <dt>2020</dt>
    <dd><span lang="en">Merit Student Award</span><span lang="zh">三好学生</span></dd>
  </dl>
</section>
