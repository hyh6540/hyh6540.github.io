---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

<style>
.pub-tag {
  display: inline-block;
  padding: 0.08em 0.52em;
  margin-right: 0.45em;
  border-radius: 0.38em;
  background: #eef6ff;
  color: #6fa4d8;
  font-size: 0.92em;
  font-weight: 600;
  white-space: nowrap;
}
</style>

<p style="font-size: 1.05em; line-height: 1.8;">
Hi, I am Yinghui He (何映晖), a Research Fellow at the College of Computing and Data Science, Nanyang Technological University (NTU). I received my Ph.D. in Information and Communication Engineering from Zhejiang University in 2023. My research interests mainly include integrated sensing and communications (ISAC), mobile computing, and device-to-device communications. I have published 50+ papers with 
 <a href='https://scholar.google.com/citations?user=ldVs-W0AAAAJ&hl'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>.
<br>
If you have any questions about my research, or if you are interested in potential collaboration, please feel free to contact me via email: yinghui.he@ntu.edu.sg.
</p>

# 🎓 Educations 

-  2018.09 - 2023.09, Ph.D. in Information and Communication Engineering, Zhejiang University, <br>
   advised by [Prof. Guanding Yu](https://person.zju.edu.cn/en/yuguanding), [Prof. Yunlong Cai](https://person.zju.edu.cn/en/ylcai), and [Prof. Jinsong Han](https://person.zju.edu.cn/en/hanjinsong).
-  2014.09 - 2018.06, B.E. in Information Engineering, Zhejiang University, 

# 💼 Experience

- 2023.11 – Present, Research Fellow, College of Computing and Data Science, Nanyang Technological University,  <br>
  working with [Prof. Jun Luo](https://personal.ntu.edu.sg/junluo/) (IEEE Fellow).

- 2017.07 – 2017.10, Research Assistant, Department of Information Engineering, The Chinese University of Hong Kong, <br>
  working with [Prof. Minghua Chen](https://www.mhchen.com/) (IEEE Fellow).


# ⭐ News
- 2026.12: One paper (µCeiver-Fi) was accepted by IEEE TMC.
- 2026.10: One paper was accepted by IEEE TMC.
- 2026.09: One paper was accepted by IEEE TPAMI and one paper was accepted by IEEE Communications Surveys & Tutorials.
- 2026.08: DeepStream and PrivISAC were accepted by IEEE TMC. Two papers were accepted at IEEE GLOBECOM.
- 2026.07: One paper was accepted by IEEE TWC. Congratulations to Weiwei, and also on her successfully obtaining her master's degree (this March).
- 2026.05: I am honored to serve as a Session Chair for IEEE INFOCOM 2026.
- 2026.05: I was selected for the MobiSys 2026 Rising Star Forum for research on wireless integrated sensing and communications.
- 2026.04: RespirFi was accepted by IEEE IoT-J. We released the demo video. 

# 📝 Publications (Selected)  \* co-first author &nbsp;&nbsp; # corresponding author
## Journal
1. <span class="pub-tag">[IEEE TMC'26]</span> **Y. He**, X. Li, and J. Luo, “[Commodity Multi-Link Wi-Fi Sensing for Fine-Grained 3D Human Pose Estimation](https://ieeexplore.ieee.org/document/11733936),” *IEEE Trans. Mobile Comput.*, early access, doi: 10.1109/TMC.2026.3763633, 2026. [[PDF]](https://www.researchgate.net/publication/418798969_Commodity_Multi-Link_Wi-Fi_Sensing_for_Fine-Grained_3D_Human_Pose_Estimation)
1. <span class="pub-tag">[IEEE TMC'27]</span> Z. Ye, **Y. He#**, G. Yu, and P. Loskot#, “[Edge-Assisted Multimodal UAV Localization with Resource-Efficient Compression and Robust Fusion](https://ieeexplore.ieee.org/document/11733936),” *IEEE Trans. Mobile Comput.*, vol. 26, no. 1, pp. 1447-1461, Jan. 2027. [[PDF]](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11733936)
1. <span class="pub-tag">[IEEE TPAMI'26]</span> X. Li, J. Hu, **Y. He**, H. Wang, J. Gan, and J. Luo, “[Cross-Domain Multi-Person Human Activity Recognition via Near-Field Wi-Fi Sensing](https://ieeexplore.ieee.org/document/11673827),” *IEEE Trans. Pattern Anal. Mach. Intell.*, vol. 48, no. 12, pp. 17769-17784, Dec. 2026. [[PDF]](https://arxiv.org/pdf/2510.17816)
1. <span class="pub-tag">[IEEE COMST'26]</span> H. Wang, X. Li, **Y. He**, J. Hu, M. Xu, Z. Chen, F. Xiao, and J. Luo, “[Path to Diversity: A Primer on ISAC-izing Commodity Wi-Fi for Practical Deployments](https://ieeexplore.ieee.org/document/11643414),” *IEEE Commun. Surveys Tuts.*, vol. 28, pp. 6949-6982, 2026. [[PDF]](https://arxiv.org/pdf/2601.12980)
1. <span class="pub-tag">[IEEE TMC'26]</span> **Y. He**, L. Fan, L. Xie and J. Luo, "[Invisible Walls: Privacy-Preserving ISAC Empowered by Reconfigurable Intelligent Surfaces](https://ieeexplore.ieee.org/document/11643379)," *IEEE Trans. Mobile Comput.*, vol. 25, no. 11, pp. 21919-21935, Nov. 2026. [[PDF]](https://arxiv.org/pdf/2601.04488)
1. <span class="pub-tag">[IEEE TMC'26]</span> K. Chi, **Y. He**, Q. Yang, Z. Jiang, Y. Shu, Z. Wang, J. Luo, and J. Chen, "[DeepStream: Prototyping Deep Joint Source-Channel Coding for Real-Time Multimedia Transmissions](https://ieeexplore.ieee.org/document/11641261)," *IEEE Trans. Mobile Comput.*, vol. 25, no. 11, pp. 21855-21871, Nov. 2026. [[PDF]](https://arxiv.org/pdf/2509.05971v2)
1. <span class="pub-tag">[IEEE TWC'26]</span> W. Chen, **Y. He**, Z. Ye, D. Wen, and G. Yu, “[Task-Oriented Multimodal Edge Intelligence via Integrated Sensing-Communication-Computation](https://ieeexplore.ieee.org/abstract/document/11610640),” *IEEE Trans. Wireless Commun.*, vol. 25, pp. 20071-20085, 2026. [[PDF]](https://arxiv.org/pdf/2607.03907)
1. <span class="pub-tag">[IEEE IOT-J'26]</span> H. Wang, J. Liu#, **Y. He#**, G. Yu, and J. Han, "[High-Fidelity and Location-Robust Respiratory Waveform Monitoring with Single-Antenna WiFi](https://ieeexplore.ieee.org/document/11494783)," *IEEE Internet Things J.*, vol. 13, no. 13, pp. 29913-29928, Jul. 2026. [[PDF]](https://arxiv.org/pdf/2604.20397) [[demo]](pdf/RespirFi_demo.mp4)
1. <span class="pub-tag">[IEEE TMC'26]</span> **Y. He**, M. Xu, Z. Chen, F. Xiao, and J. Luo, “[Beamforming-Enabled Integrated Sensing and Communication over Commodity Multi-User Wi-Fi](https://ieeexplore.ieee.org/document/11429155),” *IEEE Trans. Mobile Comput.*, vol. 25, no. 8, pp. 12370-12384, Aug. 2026. [[PDF]](https://www.researchgate.net/publication/401603471_Beamforming-Enabled_Integrated_Sensing_and_Communication_over_Commodity_Multi-User_Wi-Fi)
1. <span class="pub-tag">[IEEE JSAC'26]</span> K. Chi, **Y. He**, Q. Yang, Y. Shu, Z. Wang, J. Luo, and J. Chen, "[DeepGuard: Defending Deep Joint Source-Channel Coding Against Eavesdropping at Physical-Layer](https://ieeexplore.ieee.org/abstract/document/11421377)," *IEEE J. Sel. Areas Commun.*, vol. 44, pp. 4128-4143, 2026. [[PDF]](https://arxiv.org/pdf/2512.18715)
1. <span class="pub-tag">[IEEE TMC'26]</span> **Y. He**, M. Xu, X. Li, J. Hu, Z. Chen, F. Xiao, and J. Luo, “[Traffic Manipulation Via Beamforming Feedback Forgery in Practical Wi-Fi Systems](https://doi.org/10.1109/TMC.2025.3649818),” *IEEE Trans. Mobile Comput.*, vol. 25, no. 6, p. 8684-8699, Jun. 2026. [[PDF]](https://www.researchgate.net/publication/399104787_Traffic_Manipulation_via_Beamforming_Feedback_Forgery_in_Practical_Wi-Fi_Systems)
1. <span class="pub-tag">[IEEE TMC'26]</span> **Y. He**, X. Li, and J. Luo, “[Task-oriented integrated sensing and semantic communications for multi-device video analytics](https://doi.org/10.1109/TMC.2025.3641899),” *IEEE Trans. Mobile Comput.*, vol, 25, no. 5, pp. 7323-7337, May 2026. [[PDF]](https://www.researchgate.net/publication/398514846_Task-Oriented_Integrated_Sensing_and_Semantic_Communications_for_Multi-Device_Video_Analytics)
2. <span class="pub-tag">[IEEE TMC'26]</span> Z. Ye, Q. Xiao, J. Liu#, **Y. He#**, G. Yu, and J. Han, “[Practical WiFi indoor localization: Unleashing the potential of GNNs for accuracy and robustness](https://doi.org/10.1109/TMC.2025.3640665),” *IEEE Trans. Mobile Comput.*, vol, 25, no. 5, pp. 7131-7148, May 2026. [[PDF]](https://www.researchgate.net/publication/398396057_Practical_WiFi_Indoor_Localization_Unleashing_the_Potential_of_GNNs_for_Accuracy_and_Robustness)
3. <span class="pub-tag">[IEEE TCOM'26]</span> Q. Xiao, Z. Ye, **Y. He#**, J. Liu, and G. Yu, “[Meta-SimGNN: Adaptive and robust WiFi localization across dynamic configurations and diverse scenarios](https://doi.org/10.1109/TCOMM.2025.3637041),” *IEEE Trans. Commun.*, vol. 74,  pp. 1732-1746, 2026. [[PDF]](https://arxiv.org/pdf/2511.14076)
4. <span class="pub-tag">[IEEE TWC'25]</span> W. Chen, **Y. He#**, G. Yu, J. Wang, and H. Luo, “[Sensing framework design and performance optimization with action detection for ISCC](https://doi.org/10.1109/TWC.2025.3566078),” *IEEE Trans. Wireless Commun.*, vol. 24, no. 10, pp. 8361–8375, Oct. 2025. [[PDF]](https://arxiv.org/pdf/2505.02554)
5. <span class="pub-tag">[IEEE IoT-J'25]</span> L. Huang, **Y. He#**, G. Yu, J. Wang, and H. Luo, “[ISAC-Oriented beamforming feedback design and optimization for WiFi systems](https://doi.org/10.1109/JIOT.2025.3545946),” *IEEE Internet Things J.*, vol. 12, no. 12, pp. 21068–21081, Jun. 2025. [[PDF]](pdf/IoTJ24_ISAC_feedback.pdf)
6. <span class="pub-tag">[IEEE IoT-J'25]</span> Q. Xiao, **Y. He#**, G. Yu, J. Yuan, and R. Yin, “[Localization-assisted fast and robust beam optimization for mmWave communications](https://doi.org/10.1109/JIOT.2024.3520945),” *IEEE Internet Things J.*, vol. 12, no. 9, pp. 12383–12396, May 2025. [[PDF]](https://www.researchgate.net/publication/390155355_Localization-Assisted_Fast_and_Robust_Beam_Optimization_for_mmWave_Communications)
7. <span class="pub-tag">[IEEE CL'24]</span> D. Wang, W. Chen, **Y. He#**, J. Wang, H. Luo, and G. Yu, “[Experimental study on ISAC performance with different sensing sequences](https://doi.org/10.1109/LCOMM.2024.3455779),” *IEEE Commun. Lett.*, vol. 28, no. 11, pp. 2538–2542, Nov. 2024. [[PDF]](https://www.researchgate.net/publication/383829313_Experimental_Study_on_ISAC_Performance_with_Different_Sensing_Sequences)
9. <span class="pub-tag">[IEEE JSAC'24]</span> **Y. He**, J. Liu, M. Li, G. Yu, and J. Han, “[Forward-compatible integrated sensing and communication for WiFi](https://doi.org/10.1109/JSAC.2024.3413955),” *IEEE J. Sel. Areas Commun.*, vol. 42, no. 9, pp. 2440–2456, Sep. 2024. [[PDF]](pdf/JSAC24_SenCom.pdf)
10. <span class="pub-tag">[IEEE TWC'24]</span> **Y. He**, G. Yu, Z. Tang, J. Wang, and H. Luo, “[A dual-functional sensing-communication waveform design based on OFDM](https://doi.org/10.1109/TWC.2024.3448456),” *IEEE Trans. Wireless Commun.*, vol. 23, no. 11, pp. 16962–16975, Nov. 2024. [[PDF]](https://www.researchgate.net/publication/383587934_A_Dual-Functional_Sensing-Communication_Waveform_Design_Based_on_OFDM) [[Link]](https://mp.weixin.qq.com/s/nKvOoKc22pvpO260474wUg)
11. <span class="pub-tag">[IEEE TWC'24]</span> **Y. He**, G. Yu, Y. Cai, and H. Luo, “[Integrated sensing, computation, and communication: System framework and performance optimization](https://doi.org/10.1109/TWC.2023.3285869),” *IEEE Trans. Wireless Commun.*, vol. 23, no. 2, pp. 1114–1128, Feb. 2024. [[PDF]](https://arxiv.org/pdf/2211.04022)  [[Link]](https://mp.weixin.qq.com/s/2LcOItNxGvDNowNlszZX2Q) **ESI Highly Cited**
12. <span class="pub-tag">[IEEE IoT-J'24]</span> Q. Chen, **Y. He#**, G. Yu, C. Xu, M. Liu, and Z. Li, “[KBMP: Kubernetes-orchestrated IoT online battery monitoring platform](https://doi.org/10.1109/JIOT.2024.3395501),” *IEEE Internet Things J.*, vol. 11, no. 14, pp. 25358–25370, Jul. 2024. [[PDF]](pdf/IOTJ24_KBMP.pdf)
15. <span class="pub-tag">[IEEE TCOM'22]</span> **Y. He**, Y. Cai, G. Yu, and K. K. Wong, “[Joint transceiver design for dual-functional full-duplex relay aided radar-communication systems](https://doi.org/10.1109/TCOMM.2022.3216334),” *IEEE Trans. Commun.*, vol. 70, no. 12, pp. 8355–8369, Dec. 2022. [[PDF]](pdf/TCOM22_relay_radar.pdf)
16. <span class="pub-tag">[IEEE JSAC'22]</span> **Y. He**, Y. Cai, H. Mao, and G. Yu, “[RIS-assisted communication radar coexistence: Joint beamforming design and analysis](https://doi.org/10.1109/JSAC.2022.3155507),” *IEEE J. Sel. Areas Commun.*, vol. 40, no. 7, pp. 2131–2145, Jul. 2022. [[PDF]](https://arxiv.org/pdf/2201.07399) **ESI Highly Cited**
17. <span class="pub-tag">[IEEE TVT'20]</span> **Y. He**, J. Ren, G. Yu, and J. Yuan, “[Importance-aware data selection and resource allocation in federated edge learning system](https://doi.org/10.1109/TVT.2020.3015268),” *IEEE Trans. Veh. Technol.*, vol. 69, no. 11, pp. 13593–13605, Nov. 2020.
18. <span class="pub-tag">[IEEE TWC'20]</span> **Y. He**, J. Ren, G. Yu, and Y. Cai, “[Optimizing the learning performance in mobile augmented reality systems with CNN](https://doi.org/10.1109/TWC.2020.2992329),” *IEEE Trans. Wireless Commun.*, vol. 19, no. 8, pp. 5333–5344, Aug. 2020.
20. <span class="pub-tag">[IEEE TVT'19]</span> J. Ren, G. Yu, **Y. He**, and G. Y. Li, “[Collaborative cloud and edge computing for latency minimization](https://doi.org/10.1109/TVT.2019.2897257),” *IEEE Trans. Veh. Techn.*, vol. 68, no. 5, pp. 5031--5044, May 2019. **ESI Highly Cited**
19. <span class="pub-tag">[IEEE TWC'19]</span> **Y. He**, J. Ren, G. Yu, and Y. Cai, “[D2D communications meet mobile edge computing for enhanced computation capacity in cellular networks](https://doi.org/10.1109/TWC.2019.2896999),” *IEEE Trans. Wireless Commun.*, vol. 18, no. 3, pp. 1750–1763, Mar. 2019.
20. <span class="pub-tag">[IEEE TWC'18]</span> J. Ren, G. Yu, Y. Cai, and **Y. He**, “[Latency optimization for resource allocation in mobile-edge computation offloading](https://doi.org/10.1109/TWC.2018.2847344),” *IEEE Trans. Wireless Commun.*, vol. 17, no. 8, pp. 5506--5519, Aug. 2018. **ESI Highly Cited**



## Conference
1. <span class="pub-tag">[ACM MobiCom'26]</span> L. Fan, **Y. He**, L. Xie, X. Li, and J. Luo, “[MetaVision: Enhancing Resolution for Wi-Fi Vision with Hierarchical Programmable Metasurface](),” in *Proc. ACM MobiCom*, Oct 2026, pp. 1–18. (CCF-A) [[PDF]](https://www.researchgate.net/publication/413771512_MetaVision_Enhancing_Resolution_for_Wi-Fi_Vision_with_Hierarchical_Programmable_Metasurface)
1. <span class="pub-tag">[IEEE INFOCOM'26]</span> **Y. He**, L. Fan, X. Li, and J. Luo, “[CloakFi: Metasurface-Enabled Privacy Protection for Wi-Fi Integrated Sensing and Communication](https://ieeexplore.ieee.org/abstract/document/11571421),” in *Proc. IEEE INFOCOM*, May 2026, pp. 1–10. (CCF-A) [[PDF]](https://www.researchgate.net/profile/Jun-Luo-10/publication/408229610_CloakFi_Metasurface-Enabled_Privacy_Protection_for_Wi-Fi_Integrated_Sensing_and_Communication/links/6a49c2a01681584dea2cd303/CloakFi-Metasurface-Enabled-Privacy-Protection-for-Wi-Fi-Integrated-Sensing-and-Communication.pdf)
2. <span class="pub-tag">[ACM/IEEE SenSys'26]</span> L. Fan, **Y. He\***, L. Xie, S. Zhang, and J. Luo, “[Sense with Polyface Mirror: Enhancing Wi-Fi Sensing Diversity via Programmable Metasurfaces](https://doi.org/10.1145/3774906.3800469),”  in *Proc. ACM/IEEE SenSys*, May 2026, pp. 1–15. (CCF-B) [[PDF]](https://dl.acm.org/doi/epdf/10.1145/3774906.3800469)
3. <span class="pub-tag">[ACM MobiCom'25]</span> X. Li, **Y. He#**, and J. Luo, “[µCeiver-Fi: Exploiting spectrum resources of multi-link receiver for fine-granularity Wi-Fi sensing](https://doi.org/10.1145/3680207.3765263),” in *Proc. ACM MobiCom*, Hong Kong, China, Nov. 2025, pp. 1–16. (CCF-A) [[PDF]](https://dl.acm.org/doi/epdf/10.1145/3680207.3765263)
4. <span class="pub-tag">[ACM UbiComp'25]</span> **Y. He#**, M. Xu, Z. Chen, F. Xiao, and J. Luo, “[Beam-Fi: Integrated sensing and communication via MU-MIMO upon Commodity Wi-Fi](https://doi.org/10.1145/3749477),” in *Proc. ACM UbiComp/IMWUT*, Sep. 2025, pp. 1–22. (CCF-A) [[PDF]](https://dl.acm.org/doi/epdf/10.1145/3749477)
5. <span class="pub-tag">[IEEE INFOCOM'25]</span> **Y. He**, M. Xu, F. Xiao, and J. Luo, “[VersaBeam: Versatile beamforming for integrated sensing and communication over commodity Wi-Fi](https://doi.org/10.1109/INFOCOM55648.2025.11044469),” in *Proc. IEEE INFOCOM*, May 2025, pp. 1–10. (CCF-A) [[PDF]](https://www.researchgate.net/publication/387953717_VersaBeam_Versatile_Beamforming_for_Integrated_Sensing_and_Communication_over_Commodity_Wi-Fi)
6.  <span class="pub-tag">[ISOC NDSS'25]</span> R. Xiao, X. Chen, **Y. He**, J. Han, and J. Han, “[Lend me your beam: Privacy implications of beamforming feedback packets in WiFi](https://www.ndss-symposium.org/ndss-paper/lend-me-your-beam-privacy-implications-of-plaintext-beamforming-feedback-in-wifi/),” in *ISOC NDSS*, Feb. 2025, pp. 1--17. (CCF-A) [[PDF]](https://www.ndss-symposium.org/wp-content/uploads/2025-5-paper.pdf)
7. <span class="pub-tag">[ACM MobiCom'24]</span> M. Xu, **Y. He\***, X. Li, J. Hu, Z. Chen, F. Xiao, and J. Luo, “[Beamforming made malicious: Manipulating Wi-Fi traffic via beamforming feedback forgery](https://doi.org/10.1145/3636534.3690669),” in *Proc. ACM MobiCom*, Nov. 2024, pp. 1–15. (CCF-A) [[PDF]](https://dl.acm.org/doi/epdf/10.1145/3636534.3690669)
8. <span class="pub-tag">[IEEE ICC Workshops'24]</span> **Y. He**, Y. Cai, and G. Yu, “[Beamforming design with bilevel optimization for RIS-assisted SWIPT systems](https://doi.org/10.1109/ICCWorkshops59551.2024.10615292),” in *Proc. IEEE ICC Workshops*, Jun. 2024, pp. 1–6. [[PDF]](pdf/ICCWK24-bilevel.pdf) [[PPT]](pdf/ICC2024-bilevel.pptx) [[Best paper]](pdf/ICC2024-bilevel.jpg)
9. <span class="pub-tag">[ACM MobiCom'23]</span> **Y. He**, J. Liu\*, M. Li, G. Yu, J. Han, and K. Ren, “[SenCom: Integrated sensing and communication with practical WiFi](https://doi.org/10.1145/3570361.3613274),” in *Proc. ACM MobiCom*, Oct. 2023, pp. 1–16. (CCF-A) [[PDF]](https://dl.acm.org/doi/epdf/10.1145/3570361.3613274) [[PPT]](pdf/MobiCom23_isac_wifi.pptx) [[Link]](https://mp.weixin.qq.com/s/zjVjc_VMNuqTiylfPpaifQ)
10. <span class="pub-tag">[IEEE ICC'23]</span> **Y. He**, G. Yu, Y. Cai, and H. Luo, “[Performance optimization in integrated sensing, computation, and communication systems](https://doi.org/10.1109/ICC45041.2023.10279215),” in *Proc. IEEE ICC*, May 2023, pp. 1–6. 
11. <span class="pub-tag">[IEEE GLOBECOM'20]</span> **Y. He**, J. Ren, G. Yu, and J. Yuan, “[Resource allocation for wireless federated edge learning based on data importance](https://doi.org/10.1109/GLOBECOM42002.2020.9322155),” in *Proc. IEEE GLOBECOM*, Dec. 2020, pp. 1–6.
12. <span class="pub-tag">[IEEE ICC'20]</span> **Y. He**, J. Ren, G. Yu, and Y. Cai, “[Optimizing the learning accuracy in mobile augmented reality systems with CNN](https://doi.org/10.1109/ICC40277.2020.9149000),” in *Proc. IEEE ICC*, Jun. 2020, pp. 1–6.
13. <span class="pub-tag">[IEEE ICC'19]</span> **Y. He**, J. Ren, G. Yu, and Y. Cai, “[Joint computation offloading and resource allocation in D2D enabled MEC networks](https://doi.org/10.1109/ICC.2019.8761169),” in *Proc. IEEE ICC*, Oct. 2019, pp. 1–6.

# 🏅 Honors and Awards
- 2026.10, **[Top 2% Scientists Worldwide](https://elsevier.digitalcommonsdata.com/datasets/btchxktzyw/9)**, Stanford University
- 2026.06, **ACM MobiSys Rising Star**, ACM MobiSys
- 2025.09, **[Top 2% Scientists Worldwide](https://elsevier.digitalcommonsdata.com/datasets/btchxktzyw/8)**, Stanford University
- 2024.09, **[Top 2% Scientists Worldwide](https://elsevier.digitalcommonsdata.com/datasets/btchxktzyw/7)**, Stanford University
- 2024.06, **Best Paper Award**, IEEE ICC Workshop on NGATFWN
- 2020.12, **National Scholarship**, Ministry of Education, PRC 
- 2016.11, **National Scholarship**, Ministry of Education, PRC 
  
# 🤝 Professional Service
- Reviewer for leading journals including IEEE JSAC, IEEE TWC, IEEE TMC, IEEE TCOM, IEEE TVT, and IEEE Internet of Things Journal.
- **Distinguished Reviewer** for [ACM TOSN](https://dl.acm.org/journal/tosn/editorial-board#distinguished-reviewer-board), [ACM TIOT](https://dl.acm.org/journal/tiot/editorial-board#distinguished-reviewers).
- Technical Program Committee (TPC) Member for IEEE ICC (2027), IEEE GLOBECOM (2026), IEEE WCNC (2024–2027), and IEEE WCSP (2021, 2023, 2024).
- Session Chair for IEEE INFOCOM 2026

  
