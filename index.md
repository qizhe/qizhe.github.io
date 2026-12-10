---
layout: default
title: Qizhe Cai
---

<div class="container">
  <aside class="sidebar">
    <img src="{{ '/assets/images/qizhec.jpeg' | relative_url }}" alt="Qizhe Cai" class="profile-image">

    <div class="name-block">
      <h1>Qizhe Cai</h1>
      <div class="title">Assistant Professor</div>
      <div class="contact-line">Department of Computer Science</div>
      <div class="contact-line">University of Virginia</div>
      <div class="contact-line"><a href="mailto:caiqizhe@virginia.edu">caiqizhe@virginia.edu</a></div>
    </div>

    <div class="social-links">
      <a href="https://scholar.google.com/citations?user=">Google Scholar</a>
      <a href="https://github.com/">GitHub</a>
      <a href="https://www.linkedin.com/">LinkedIn</a>
    </div>
  </aside>

  <main class="content">
    <div class="box">
      <p>
        I am an Assistant Professor in the
        <a href="https://engineering.virginia.edu/departments/computer-science">Department of Computer Science</a>
        at the University of Virginia.
      </p>

      <p>
        I received my Ph.D. in Computer Science from
        <a href="https://www.cs.cornell.edu/">Cornell University</a>,
        where I was advised by
        <a href="https://www.cs.cornell.edu/~ragarwal/">Rachit Agarwal</a>.
        Before that, I earned my Master’s degree from
        <a href="https://www.cs.princeton.edu/">Princeton University</a>,
        where I was advised by
        <a href="https://www.cs.princeton.edu/~jrex/">Jennifer Rexford</a>.
        I completed my undergraduate studies in computer science at the
        <a href="https://cse.engin.umich.edu/">University of Michigan</a>.
      </p>

      <p>
        My research broadly spans computer networks, operating systems, and computer hardware.
      </p>

      <div class="highlight-box">
        <p>
          I am recruiting Ph.D. students for Fall 2027. If you are interested in working with me,
          please email me with your CV and research interests. Please also apply to the
          <a href="https://engineering.virginia.edu/department/computer-science/academics/graduate-programs/phd-computer-science">UVA CS Ph.D. program</a>
          and mention my name in your statement.
        </p>
      </div>
    </div>

    <div class="box">
      <h2 id="news">News</h2>
      <ul class="news-list">
		<li><strong>[May ’26]</strong> Understanding Network Stack Latency is accepted to <strong>SIGCOMM ’26</strong>. Congrats to Tianyu!</li>
        <li><strong>[Mar ’26]</strong> Sepia is accepted to <strong>OSDI ’26</strong>.</li>
        <li><strong>[Feb ’26]</strong> Serving on the <a href="https://conferences.sigcomm.org/sigcomm/2026/#!/home">SIGCOMM ’26 Program Committee</a>.</li>
        <li><strong>[Dec ’25]</strong> Serving on the <a href="https://conferences.sigcomm.org/co-next/2026/#!/home">CoNEXT ’26 Program Committee</a>.</li>
        <li><strong>[Oct ’25]</strong> Giving an invited talk at <a href="https://gitlab.com/purnet-lab/purnet-lab.gitlab.io/-/wikis/Weekly-Seminar">Purdue University</a>.</li>
        <li><strong>[Oct ’25]</strong> Giving a guest lecture at <a href="https://www.skku.edu/eng/index.do">Sungkyunkwan University</a>.</li>
        <li><strong>[Jul ’25]</strong> Co-chairing the <a href="https://conferences.sigcomm.org/sigcomm/2025/">SIGCOMM ’25 Artifact Evaluation Committee</a>.</li>
        <li><strong>[Jul ’25]</strong> Joining UVA as an Assistant Professor.</li>
        <li><strong>[Mar ’25]</strong> Serving on the <a href="https://www.usenix.org/conference/nsdi26#venue">NSDI ’26 Program Committee</a>.</li>
      </ul>
    </div>

    <div class="box">
      <h2 id="students">Students</h2>
      <ul class="simple-list">
        <li><a href="https://www.cs.virginia.edu/~ktq4vj/">Tianyu Zuo</a></li>
      </ul>
    </div>

    <div class="box">
      <h2 id="publications">Selected Publications</h2>
      <div class="publication">
        <p><strong>Understanding Host Network Stack Latency</strong><br>
        Tianyu Zuo, Jaehyun Hwang, Ao Tang, Rachit Agarwal, Qizhe Cai<br>
        <i>ACM SIGCOMM 2026</i><br>
        <a href="{{ '/papers/latency.pdf' | relative_url }}">[paper]</a></p>
      </div>
      <div class="publication">
        <p><strong>When DDIO Meets Page Coloring: Revisiting DDIO Performance with Sepia</strong><br>
        Changwoo Song, Sanghyun Kim, Jinhyeok Oh, Qizhe Cai, Joonsung Kim, Jaehyun Hwang<br>
        <i>USENIX OSDI 2026</i><br>
        <a href="{{ '/papers/sepia.pdf' | relative_url }}">[paper]</a>
        <a href="https://github.com/skku-syslab/sepia">[github]</a></p>
      </div>

      <div class="publication">
        <p><strong>Fast &amp; Safe IO Memory Protection</strong><br>
        Benny Rubin, Saksham Agarwal, Qizhe Cai, Rachit Agarwal<br>
        <i>ACM SOSP 2024</i><br>
        <a href="{{ '/papers/fands.pdf' | relative_url }}">[paper]</a>
        <a href="https://github.com/host-architecture/Fast-and-Safe-IO-Memory-Protection">[github]</a></p>
      </div>

      <div class="publication">
        <p><strong>Building Networked Systems for Terabit Ethernet (Ph.D. thesis)</strong><br>
        Qizhe Cai, Cornell University, August 2024<br>
        <a href="{{ '/papers/phd-thesis.pdf' | relative_url }}">[paper]</a></p>
      </div>

      <div class="publication">
        <p><strong>High-throughput and Flexible Host Networking for Accelerated Computing</strong><br>
        Athinagoras Skiadopoulos, Zhiqiang Xie, Mark Zhao, Qizhe Cai, et al.<br>
        <i>USENIX OSDI 2024</i><br>
        <a href="{{ '/papers/host-networking-accelerators.pdf' | relative_url }}">[paper]</a></p>
      </div>

      <div class="publication">
        <p><strong>Harmony: A Congestion-free Datacenter Architecture</strong><br>
        Saksham Agarwal, Qizhe Cai, Rachit Agarwal, David Shmoys, Amin Vahdat<br>
        <i>USENIX NSDI 2024</i><br>
        <a href="{{ '/papers/harmony.pdf' | relative_url }}">[paper]</a>
        <a href="#">[github]</a></p>
      </div>

      <div class="publication">
        <p><strong>Towards µs Tail Latency and Terabit Ethernet: Disaggregating the Host Network Stack</strong><br>
        Qizhe Cai, Midhul Vuppalapati, Jaehyun Hwang, Christos Kozyrakis, Rachit Agarwal<br>
        <i>ACM SIGCOMM 2022</i><br>
        <a href="{{ '/papers/netchannel.pdf' | relative_url }}">[paper]</a>
        <a href="https://github.com/Terabit-Ethernet/NetChannel">[github]</a></p>
      </div>

      <div class="publication">
        <p><strong>dcPIM: Near-Optimal Proactive Datacenter Transport</strong><br>
        Qizhe Cai, Mina Tahmasbi Arashloo, Rachit Agarwal<br>
        <i>ACM SIGCOMM 2022</i><br>
        <a href="{{ '/papers/dcpim.pdf' | relative_url }}">[paper]</a>
        <a href="https://github.com/Terabit-Ethernet/dcPIM">[github]</a></p>
      </div>

      <div class="publication">
        <p><strong>Understanding Host Network Stack Overheads</strong><br>
        Qizhe Cai, Shubham Chaudhary, Midhul Vuppalapati, Jaehyun Hwang, Rachit Agarwal<br>
        <i>ACM SIGCOMM 2021</i><br>
        <a href="{{ '/papers/tcp_2021.pdf' | relative_url }}">[paper]</a>
        <a href="https://github.com/Terabit-Ethernet/Understanding-network-stack-overheads-SIGCOMM-2021">[github]</a></p>
      </div>

      <div class="publication">
        <p><strong>TCP ≈ RDMA: CPU-efficient Remote Storage Access with i10</strong><br>
        Jaehyun Hwang, Qizhe Cai, Ao Tang, Rachit Agarwal<br>
        <i>USENIX NSDI 2020</i><br>
        <a href="{{ '/papers/i10.pdf' | relative_url }}">[paper]</a>
        <a href="https://github.com/i10-kernel/i10-implementation">[github]</a></p>
      </div>

      <div class="publication">
        <p><strong>Network-Wide Heavy Hitter Detection for Real-Time Telemetry (Master’s Thesis)</strong><br>
        Qizhe Cai, Princeton University, June 2018<br>
        <a href="{{ '/papers/master_thesis.pdf' | relative_url }}">[paper]</a></p>
      </div>

      <div class="publication">
        <p><strong>Network-Wide Heavy Hitter Detection with Commodity Switches</strong><br>
        Rob Harrison, Qizhe Cai, Arpit Gupta, Jennifer Rexford<br>
        <i>ACM SOSR 2018</i><br>
        <a href="{{ '/papers/sosr-18.pdf' | relative_url }}">[paper]</a></p>
      </div>
    </div>

    <div class="box">
      <h2 id="teaching">Teaching</h2>
      <ul class="simple-list">
        <li>Fall 2026: <a href="https://www.qizhecai.com/cs6501-fall26/">CS 6501: Datacenter Network Infrastructure</a></li>
        <li>Spring 2026: <a href="https://www.qizhecai.com/cs4457-sp26/">CS 4457: Computer Networks</a></li>
        <li>Fall 2025: <a href="https://www.qizhecai.com/cs6501-fall25/">CS 6501: Datacenter Network Infrastructure</a></li>
      </ul>
    </div>

    <h3>Program Committee Member</h3>
    <ul class="simple-list">
      <li><strong>2027:</strong>
        <a href="https://conferences.sigcomm.org/sigcomm/2027/">SIGCOMM</a>,
        <a href="https://sosp.org/">SOSP</a>,
        <a href="https://atc.sigops.org/2027/">ATC</a>
      </li>
      <li><strong>2026:</strong>
        <a href="https://conferences.sigcomm.org/sigcomm/2026/#!/home">SIGCOMM</a>,
        <a href="https://conferences.sigcomm.org/co-next/2026/#!/home">CoNEXT</a>,
        <a href="https://www.usenix.org/conference/nsdi26">NSDI</a>
      </li>
      <li><strong>2025:</strong>
        <a href="https://conferences.sigcomm.org/sigcomm/2025/">SIGCOMM</a> (AEC Co-Chair)
      </li>
      <li><strong>2024:</strong>
        <a href="https://sysdw24.github.io">SOSP SysDW Workshop</a>
      </li>
    </ul>


      <h3>External Reviewer</h3>
      <ul class="simple-list">
        <li>IEEE Transactions on Network and Service Management</li>
        <li>IEEE Transactions on Mobile Computing</li>
        <li>Computer Networks</li>
        <li>IEEE Transactions on Consumer Electronics</li>
        <li>IEEE Network Magazine</li>
      </ul>
    </div>

    <div class="box">
      <h2 id="awards">Awards</h2>
      <ul class="simple-list">
        <li><a href="https://research.facebook.com/blog/2022/2/announcing-the-recipients-of-the-2022-meta-phd-research-fellowship/">Meta Fellowship 2022</a></li>
      </ul>
    </div>
  </main>
</div>