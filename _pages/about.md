---
layout: folio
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

<section class="chapter" id="-internships">
  <h2><span lang="en">Internships</span><span lang="zh">实习经历</span></h2>
  <div>
    <p class="meta">2025.04 – 2025.07</p>
    <h3><a href="https://www.goerdynamics.com/">GoerDynamics-Dynaudio Lab</a></h3>
    <p lang="en">Audio algorithm research, China. During my internship, I worked on end-to-end parametric equalizer prediction models for automotive audio systems, aiming to simplify and automate the manual sound tuning process. This work was carried out under the supervision of Technical Lead <a href="https://linkedin.com/in/jörg-lichtenstein-耀歌-b1a655187">Jörg Lichtenstein</a>.</p>
    <p lang="zh">在中国从事音频算法研究。在技术负责人 <a href="https://linkedin.com/in/jörg-lichtenstein-耀歌-b1a655187">Jörg Lichtenstein</a> 的指导下，我研究了用于车载音响系统的端到端参数均衡器预测模型，目标是简化手动调音过程并实现自动化。</p>
  </div>
</section>

<section class="chapter" id="-publications">
  <h2><span lang="en">Publications</span><span lang="zh">论文</span></h2>
  <div>
    <article>
      <p class="meta">ICASSP 2026</p>
      <h3>Multi-Scale Physiologically-Motivated Alignment for Auditory Attention Decoding</h3>
      <p class="authors"><strong>Yuxuan Ma</strong>, etc.</p>
      <p lang="en">We propose a method for the auditory attention decoding (AAD) match–mismatch paradigm that explicitly models the temporal latency between EEG and speech representations, enabling more accurate time alignment across modalities.</p>
      <p lang="zh">在听觉注意力解码（AAD）的匹配与失配任务中，我们显式建模脑电与语音表征之间的时延，以提高跨模态时间对齐的精度。</p>
      <div class="resources">
        <span class="status"><span lang="en">Paper under review</span><span lang="zh">论文审稿中</span></span>
        <a href="images/Alignment.jpg"><span lang="en">Figure</span><span lang="zh">查看配图</span></a>
      </div>
    </article>
    <article>
      <p class="meta">ICASSP 2026</p>
      <h3>Ear-Acoustic Authentication with Personalized Music: Binaural Robustness against Playback Attacks</h3>
      <p class="authors">Tongxi Chen, <strong>Yuxuan Ma</strong>, etc.</p>
      <p lang="en">We explore the feasibility of ear-canal–based acoustic probing signals for continuous user authentication, and evaluate the system’s robustness against imitation attacks.</p>
      <p lang="zh">我们探索利用耳道声学探测信号进行持续身份认证的可行性，并评估系统面对模仿攻击时的鲁棒性。</p>
      <div class="resources">
        <span class="status"><span lang="en">Paper under review</span><span lang="zh">论文审稿中</span></span>
        <a href="images/EAR.png"><span lang="en">Figure</span><span lang="zh">查看配图</span></a>
      </div>
    </article>
    <article>
      <p class="meta">ICIC 2025</p>
      <h3>HERMES: Heterogeneous Mixture of Experts Based on Segments for Auditory Attention Decoding</h3>
      <p class="authors"><strong>Yuxuan Ma</strong>, Jun Xue, Jinqiu Sang</p>
      <p lang="en">We investigate learning-based approaches for bridging the representation gap between EEG and speech modalities, aiming to improve cross-modal alignment and matching.</p>
      <p lang="zh">我们研究如何利用学习方法缩小脑电和语音之间的表征差异，改善跨模态对齐与匹配。</p>
      <div class="resources">
        <a href="https://link.springer.com/chapter/10.1007/978-981-95-0027-7_16"><span lang="en">Paper</span><span lang="zh">论文</span></a>
        <a href="images/HERMES.JPG"><span lang="en">Figure</span><span lang="zh">查看配图</span></a>
      </div>
    </article>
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
