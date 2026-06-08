<script setup>
import { computed, ref } from 'vue';

const assetPath = (path) => `${import.meta.env.BASE_URL}${path}`;

const navItems = [
  { label: 'About', href: '#about' },
  { label: 'Skills', href: '#skills' },
  { label: 'Projects', href: '#projects' },
  { label: 'VA Support', href: '#va-support' },
  { label: 'Experience', href: '#experience' },
  { label: 'Contact', href: '#contact' },
];

const skillGroups = [
  {
    title: 'Frontend',
    skills: ['Vue', 'JavaScript', 'HTML', 'CSS', 'Responsive UI'],
  },
  {
    title: 'Backend',
    skills: ['Laravel', 'MySQL', 'REST workflows', 'Authentication', 'CRUD systems'],
  },
  {
    title: 'Deployment & Tools',
    skills: ['Railway', 'Git', 'GitHub', 'Vite', 'Documentation'],
  },
  {
    title: 'Automation',
    skills: ['Playwright', 'Robot', 'GoHighLevel', 'Workflow testing', 'Role-based testing'],
  },
  {
    title: 'Virtual Assistant',
    skills: ['Data management', 'Scheduling', 'Research', 'Documentation', 'Admin support'],
  },
  {
    title: 'IT Support',
    skills: ['Troubleshooting', 'User support', 'System checking', 'Issue documentation', 'Remote support'],
  },
];

const projects = [
  {
    title: 'OSAS Information Management System',
    type: 'Delivered Project',
    summary:
      'A student affairs information management platform designed to organize OSAS records and support reporting through descriptive and predictive algorithm features.',
    details: [
      'Managed structured student-related information for easier tracking and retrieval.',
      'Integrated analytics features to help summarize data and support decision-making.',
      'Built practical workflows for users who need clear records, reports, and system reliability.',
    ],
    images: [
      {
        src: assetPath('projects/osas/landing.png'),
        alt: 'OSAS information management system landing page',
        label: 'Landing Page',
      },
      {
        src: assetPath('projects/osas/publications.png'),
        alt: 'OSAS publications and galleries section',
        label: 'Publications',
      },
      {
        src: assetPath('projects/osas/services.png'),
        alt: 'OSAS services section with student affairs units',
        label: 'Services',
      },
      {
        src: assetPath('projects/osas/about.png'),
        alt: 'OSAS about section with student affairs statistics',
        label: 'About',
      },
    ],
    stack: ['Laravel', 'MySQL', 'JavaScript', 'Analytics'],
  },
  {
    title: 'UMYF Delegates and Event Management System',
    type: 'Delivered Project',
    summary:
      'A delegates information and event management system for organizing participant records and event-related administrative work.',
    details: [
      'Handled delegate profiles, event information, and organized record management.',
      'Supported event administrators with cleaner data flow and easier access to information.',
      'Focused on reducing manual tracking work for registration and event coordination.',
    ],
    images: [
      {
        src: assetPath('projects/umyf/dashboard.png'),
        alt: 'UMYF system dashboard with event and delegate metrics',
        label: 'Dashboard',
      },
      {
        src: assetPath('projects/umyf/registrations.png'),
        alt: 'UMYF event registrations table and delegate management tools',
        label: 'Registrations',
      },
      {
        src: assetPath('projects/umyf/checkins.png'),
        alt: 'UMYF check-in page with registered delegate status list',
        label: 'Check-ins',
      },
      {
        src: assetPath('projects/umyf/system-settings.png'),
        alt: 'UMYF system settings page for local churches and roles',
        label: 'System Settings',
      },
    ],
    stack: ['Vue', 'Laravel', 'MySQL'],
  },
  {
    title: 'SaaS CRM',
    type: 'Internship Project',
    summary:
      'Internship work involving CRM-related features for managing business and customer information inside a SaaS environment.',
    details: [
      'Worked with customer-management workflows and business application interfaces.',
      'Contributed to structured data handling, usability, and CRM process support.',
      'Gained practical exposure to software development in a professional project setting.',
    ],
    stack: ['Vue', 'Laravel', 'MySQL', 'SaaS'],
  },
  {
    title: 'Coffee Shop Inventory Management System',
    type: 'Personal Project',
    summary:
      'A business-focused inventory management system concept for monitoring coffee shop products, stock movement, and daily operations.',
    details: [
      'Designed workflows for product tracking, stock updates, and inventory visibility.',
      'Organized records to help business users understand item availability and movement.',
      'Built as a practical system for small-business operations and admin tasks.',
    ],
    stack: ['Laravel', 'MySQL', 'JavaScript'],
  },
  {
    title: 'Alumni Portal and Appointment Scheduler',
    type: 'Personal Project',
    summary:
      'A portal and scheduling project for managing alumni information and appointment-related workflows.',
    details: [
      'Created structure for alumni records, profile access, and appointment requests.',
      'Focused on organized user information and smoother booking coordination.',
      'Shows experience with portal-style systems, data records, and scheduling workflows.',
    ],
    stack: ['Vue', 'Laravel', 'MySQL'],
  },
];

const allProjectImages = projects.flatMap((project) =>
  (project.images || []).map((image) => ({
    ...image,
    project: project.title,
  })),
);

const activeImageIndex = ref(null);

const activeImage = computed(() =>
  activeImageIndex.value === null ? null : allProjectImages[activeImageIndex.value],
);

const openImageViewer = (src) => {
  const index = allProjectImages.findIndex((image) => image.src === src);
  activeImageIndex.value = index === -1 ? null : index;
};

const closeImageViewer = () => {
  activeImageIndex.value = null;
};

const showNextImage = () => {
  if (activeImageIndex.value === null) return;
  activeImageIndex.value = (activeImageIndex.value + 1) % allProjectImages.length;
};

const showPreviousImage = () => {
  if (activeImageIndex.value === null) return;
  activeImageIndex.value =
    (activeImageIndex.value - 1 + allProjectImages.length) % allProjectImages.length;
};

const serviceTracks = [
  {
    title: 'Web Development',
    text: 'I build web applications that handle records, workflows, dashboards, and user-facing operations.',
    points: ['Vue interfaces', 'Laravel backends', 'MySQL databases', 'Railway deployment'],
  },
  {
    title: 'Virtual Assistant',
    text: 'I can support teams with organized admin work, research, documentation, scheduling, and data handling.',
    points: ['Data entry and cleanup', 'Calendar and appointment support', 'Online research', 'Process documentation'],
  },
  {
    title: 'IT Support',
    text: 'I can help users diagnose common technical issues, document problems, and keep systems easier to use.',
    points: ['Basic troubleshooting', 'User support', 'Issue tracking', 'Technical documentation'],
  },
];

const timeline = [
  {
    label: 'Delivered Project',
    title: 'OSAS Information Management System',
    text: 'Developed a management system with descriptive and predictive algorithm features for organized student affairs information and reporting.',
  },
  {
    label: 'Delivered Project',
    title: 'UMYF Delegates and Event Management System',
    text: 'Delivered a system for delegate records and event information management, focused on cleaner coordination and admin workflows.',
  },
  {
    label: 'Internship',
    title: 'Junior Full Stack Developer',
    text: 'Worked on CRM-related workflows in a SaaS project environment, gaining exposure to business software and team development practices.',
    points: [
      'Engineered an end-to-end test automation project using Playwright for a Laravel and Vue-based integrated management system.',
      'Developed and maintained a Playwright automation suite to test dynamic user roles, permissions, and core system workflows.',
      'Modernized the project testing framework by implementing Playwright and collaborating on new automated testing strategies.',
    ],
  },
  {
    label: 'Academic Background',
    title: 'Information Systems and Capstone Development',
    text: 'Completed academic project work focused on system analysis, database-driven applications, documentation, and practical software development.',
  },
  {
    label: 'Personal Projects',
    title: 'Inventory, Alumni Portal, and Appointment Scheduler',
    text: 'Built personal project concepts around inventory operations, alumni records, and scheduling to strengthen practical system design.',
  },
];
</script>

<template>
  <div class="site-shell">
    <header class="topbar">
      <a class="brand" href="#top" aria-label="Lancel Jan Mangio home">
        <span class="brand-mark">LJ</span>
        <span>Lancel Jan Mangio</span>
      </a>

      <nav class="nav-links" aria-label="Main navigation">
        <a v-for="item in navItems" :key="item.href" :href="item.href">
          {{ item.label }}
        </a>
      </nav>
    </header>

    <main id="top">
      <section class="hero section">
        <div class="hero-copy reveal">
          <p class="eyebrow">Web development, IT support, and virtual assistance</p>
          <h1>Build. Support. Organize.</h1>
          <p class="hero-text">
            I am Lancel Jan Mangio. I build web systems with Vue, Laravel, MySQL,
            Railway, and JavaScript, while also supporting admin-heavy workflows such
            as data organization, documentation, scheduling, and user assistance.
          </p>
          <div class="hero-actions">
            <a class="button primary" href="#projects">View Projects</a>
            <a class="button secondary" :href="assetPath('lancel-jan-mangio-cv.pdf')" target="_blank">
              Download CV
            </a>
          </div>
        </div>

        <aside class="hero-panel reveal" aria-label="Profile highlights">
          <div class="status-row">
            <span class="status-dot"></span>
            <span>Portfolio profile</span>
          </div>
          <dl class="profile-grid">
            <div>
              <dt>Primary Track</dt>
              <dd>Web Development</dd>
            </div>
            <div>
              <dt>Additional Tracks</dt>
              <dd>IT Support, Virtual Assistant</dd>
            </div>
            <div>
              <dt>Core Stack</dt>
              <dd>Vue, Laravel, MySQL, JavaScript</dd>
            </div>
            <div>
              <dt>Deployment</dt>
              <dd>Railway</dd>
            </div>
          </dl>
        </aside>
      </section>

      <section id="about" class="section split-section">
        <div class="section-heading reveal">
          <p class="eyebrow">About</p>
          <h2>Focused on useful systems and organized support work.</h2>
        </div>
        <div class="body-copy reveal">
          <p>
            I work on business-oriented applications where clean records, reliable
            workflows, and usable interfaces matter. My development background helps
            me understand how systems are built, while my support and admin strengths
            help me work with users, organize information, and document processes clearly.
          </p>
          <p>
            My project background includes information management systems, delegate
            and event tracking, CRM work, inventory management, alumni records, and
            appointment scheduling. This makes my portfolio relevant for web developer,
            IT support, and virtual assistant roles.
          </p>
        </div>
      </section>

      <section id="skills" class="section">
        <div class="section-heading centered reveal">
          <p class="eyebrow">Skills</p>
          <h2>Tools and strengths grouped by role.</h2>
        </div>
        <div class="skill-grid">
          <article v-for="group in skillGroups" :key="group.title" class="skill-card reveal">
            <h3>{{ group.title }}</h3>
            <div class="chip-list">
              <span v-for="skill in group.skills" :key="skill" class="chip">{{ skill }}</span>
            </div>
          </article>
        </div>
      </section>

      <section id="projects" class="section">
        <div class="section-heading reveal">
          <p class="eyebrow">Projects</p>
          <h2>Selected systems and application work.</h2>
        </div>
        <div class="project-grid">
          <article v-for="project in projects" :key="project.title" class="project-card reveal">
            <div class="project-meta">{{ project.type }}</div>
            <h3>{{ project.title }}</h3>
            <p>{{ project.summary }}</p>
            <ul class="detail-list">
              <li v-for="detail in project.details" :key="detail">{{ detail }}</li>
            </ul>
            <div v-if="project.images" class="project-gallery" aria-label="Project screenshots">
              <button
                v-for="image in project.images"
                :key="image.src"
                class="project-shot"
                type="button"
                @click="openImageViewer(image.src)"
              >
                <img :src="image.src" :alt="image.alt" loading="lazy" />
                <span>{{ image.label }}</span>
              </button>
            </div>
            <div class="stack-list">
              <span v-for="item in project.stack" :key="item">{{ item }}</span>
            </div>
          </article>
        </div>
      </section>

      <section id="va-support" class="section">
        <div class="section-heading centered reveal">
          <p class="eyebrow">VA Support</p>
          <h2>Virtual assistant work backed by technical understanding.</h2>
        </div>
        <div class="service-grid">
          <article v-for="track in serviceTracks" :key="track.title" class="service-card reveal">
            <h3>{{ track.title }}</h3>
            <p>{{ track.text }}</p>
            <ul class="detail-list compact">
              <li v-for="point in track.points" :key="point">{{ point }}</li>
            </ul>
          </article>
        </div>
      </section>

      <section id="experience" class="section split-section">
        <div class="section-heading reveal">
          <p class="eyebrow">Experience</p>
          <h2>Previous work and project experience.</h2>
        </div>
        <div class="timeline">
          <article v-for="item in timeline" :key="item.title" class="timeline-item reveal">
            <span>{{ item.label }}</span>
            <h3>{{ item.title }}</h3>
            <p>{{ item.text }}</p>
            <ul v-if="item.points" class="detail-list compact timeline-points">
              <li v-for="point in item.points" :key="point">{{ point }}</li>
            </ul>
          </article>
        </div>
      </section>

      <section id="contact" class="section contact-section">
        <div class="contact-copy reveal">
          <p class="eyebrow">Contact</p>
          <h2>Let’s talk about web, support, or admin work.</h2>
          <p>
            I am open to opportunities where I can build systems, support users,
            organize information, and contribute to reliable technical operations.
          </p>
        </div>
        <div class="contact-actions reveal">
          <a
            class="button primary"
            href="https://www.linkedin.com/in/lancel-mangio-409a4b38a"
            target="_blank"
          >
            Contact on LinkedIn
          </a>
          <a class="button secondary" :href="assetPath('lancel-jan-mangio-cv.pdf')" target="_blank">
            View CV
          </a>
        </div>
      </section>
    </main>

    <div
      v-if="activeImage"
      class="image-viewer"
      role="dialog"
      aria-modal="true"
      aria-label="Project screenshot viewer"
      @click.self="closeImageViewer"
    >
      <div class="viewer-topbar">
        <div>
          <p>{{ activeImage.project }}</p>
          <h2>{{ activeImage.label }}</h2>
        </div>
        <button class="viewer-close" type="button" aria-label="Close viewer" @click="closeImageViewer">
          Close
        </button>
      </div>
      <button class="viewer-nav previous" type="button" aria-label="Previous image" @click="showPreviousImage">
        Previous
      </button>
      <img class="viewer-image" :src="activeImage.src" :alt="activeImage.alt" />
      <button class="viewer-nav next" type="button" aria-label="Next image" @click="showNextImage">
        Next
      </button>
    </div>
  </div>
</template>
