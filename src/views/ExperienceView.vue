<template>
  <div
    id="container"
    class="experience-section w-full h-full min-h-dvh"
    :style="{
      '--active-brand-color': activeExperience.brandColor,
      '--active-brand-color-secondary': activeExperience.brandColorSecondary
    }"
  >
    <header class="projects-header">
      <p class="section-kicker">Current and past work</p>
      <div class="header-grid">
        <h2 id="projects-title">experience</h2>
        <p>Insight into my professional journey.</p>
      </div>
    </header>

    <div class="experience-layout">
      <!-- container -->
      <!-- white horz bars -->
      <div class="w-0.5 h-full bg-white/20 absolute left-5 -z-10"></div>

      <div
        v-for="experience in experiences"
        :key="experience.index"
        class="flex flex-col space-x-4 min-w-full w-full mb-10"
      >
        <div class="flex flex-row">
          <div
            class="max-w-10 min-w-10 min-h-10 max-h-10 bg-orange-400 flex flex-col justify-center items-center rounded-md font-bold"
          >
            <span class="text-black"> {{ experience.index }} </span>
          </div>

          <div
            style="font-family: 'Bebas Neue', sans-serif"
            class="flex ml-10 justify-between flex-1 min-w-0 border-b border-[#FFFFFF]/30"
            v-if="experiences.length"
          >
            <h1 class="uppercase text-4xl">
              {{ experience.company }}
            </h1>
            <h1 class="uppercase text-2xl">{{ experience.duration }}</h1>
          </div>
        </div>

        <div>
          <div v-if="experiences.length" style="margin: 0" class="pl-16 space-y-2 pt-4">
            <div style="font-family: 'Bebas Neue', sans-serif" class="uppercase text-4xl">
              {{ experience.role }}
            </div>
            <p class="text-white/70 experience-desc">{{ experience.description }}</p>

            <ul class="tech-list uppercase text-white/90">
              <li v-for="tech in experience.stack" :key="tech">
                <span>{{ tech }}</span>
              </li>
            </ul>

            <div
              class="relative"
              id="freelance-section"
              v-if="experiences.length && experience.company === 'des'"
            >
            <!-- main line for gig experience -->
              <div
                class="absolute mt-2 max-w-0.5 min-w-0.5 min-h-full bg-orange-400 flex flex-col align-middle justify-center items-center rounded-md font-bold"
              ></div>

              <div>
                <div class="flex flex-row">
                  <div class="w-fit flex">
                    <div
                      class="mt-2 max-w-6 min-w-6 min-h-0.5 max-h-0.5 bg-orange-400 justify-center"
                    ></div>
                    <div
                      class="w-4 h-4 bg-orange-400 flex flex-col align-middle justify-center items-center rounded-full font-bold"
                    ></div>
                  </div>
                  <div
                    style="font-family: 'Bebas Neue', sans-serif"
                    class="flex ml-10 justify-between flex-1 min-w-0 border-b border-[#FFFFFF]/30"
                    v-if="experiences.length"
                  >
                    <h1 class="uppercase text-4xl">
                      {{ experience.company }}
                    </h1>
                    <h1 class="uppercase text-2xl">{{ experience.duration }}</h1>
                  </div>
                </div>

                <div style="margin: 0" class="pl-20 space-y-2 pt-4" v-if="experiences.length">
                  <div style="font-family: 'Bebas Neue', sans-serif" class="uppercase text-4xl">
                    {{ experience.role }}
                  </div>

                  <p class="text-white/70 experience-desc">{{ experience.description }}</p>

                  <ul class="tech-list uppercase text-white/90">
                    <li v-for="tech in experience.stack" :key="tech">
                      <span>{{ tech }}</span>
                    </li>
                  </ul>
                </div>
              </div>

              <!-- second freelance-->
              <div style="margin: 0" class="space-y-2 pt-4">
                <div class="flex flex-row">
                  <div class="w-fit flex">
                    <div
                      class="mt-2 max-w-6 min-w-6 min-h-0.5 max-h-0.5 bg-orange-400 flex flex-col align-middle justify-center items-center rounded-md font-bold"
                    ></div>
                    <div
                      class="w-4 h-4 bg-orange-400 flex flex-col align-middle justify-center items-center rounded-full font-bold"
                    ></div>
                  </div>
                  <div
                    style="font-family: 'Bebas Neue', sans-serif"
                    class="flex ml-10 justify-between flex-1 min-w-0 border-b border-[#FFFFFF]/30"
                    v-if="experiences.length"
                  >
                    <h1 class="uppercase text-4xl">
                      {{ experience.company }}
                    </h1>
                    <h1 class="uppercase text-2xl">{{ experience.duration }}</h1>
                  </div>
                </div>

                <div style="margin: 0" class="pl-20 space-y-2 pt-4" v-if="experiences.length">
                  <div style="font-family: 'Bebas Neue', sans-serif" class="uppercase text-4xl">
                    {{ experience.role }}
                  </div>

                  <p class="text-white/70 experience-desc">{{ experience.description }}</p>

                  <ul class="tech-list uppercase text-white/90">
                    <li v-for="tech in experience.stack" :key="tech">
                      <span>{{ tech }}</span>
                    </li>
                  </ul>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!--- timeline -->
    </div>
  </div>
</template>
<script lang="ts" setup>
import { ref, computed } from 'vue'

type Experience = {
  index: string
  company: string
  role: string
  duration: string
  description: string
  stack: string[]
  brandColor: string
  brandColorSecondary: string
  gigs?: Experience[]
}

let experiences: Experience[] = [
  {
    index: '01',
    company: 'des',
    role: 'Full-stack Developer',
    duration: 'Mar 2026 - Present',
    description:
      'RoosterMaker: a Windows desktop app that imports staff schedules from CSV/Excel files, validates input formats, parses shifts and auto-generates standardised DOCX rosters — eliminating manual scheduling work for clients.',
    stack: ['Vue', 'Electron', 'TypeScript', 'TailwindCSS'],
    brandColor: '#c47718',
    brandColorSecondary: '#E0A14A',
    gigs: [
      {
        index: '01',
        company: 'des',
        role: 'Full-stack Developer',
        duration: 'Mar 2026 - Present',
        description:
          'RoosterMaker: a Windows desktop app that imports staff schedules from CSV/Excel files, validates input formats, parses shifts and auto-generates standardised DOCX rosters — eliminating manual scheduling work for clients.',
        stack: ['Vue', 'Electron', 'TypeScript', 'TailwindCSS'],
        brandColor: '#c47718',
        brandColorSecondary: '#E0A14A'
      },
      {
        index: '01',
        company: 'des',
        role: 'Full-stack Developer',
        duration: 'Mar 2026 - Present',
        description:
          'RoosterMaker: a Windows desktop app that imports staff schedules from CSV/Excel files, validates input formats, parses shifts and auto-generates standardised DOCX rosters — eliminating manual scheduling work for clients.',
        stack: ['Vue', 'Electron', 'TypeScript', 'TailwindCSS'],
        brandColor: '#c47718',
        brandColorSecondary: '#E0A14A'
      }
    ]
  },
  {
    index: '02',
    company: 'colijn-IT',
    role: 'Front-end Developer',
    duration: 'Mar 2025 - Mar 2026',
    description:
      'Built and maintained an Angular/TypeScript ERP platform covering master data, finance, logistics and operations. Refactored ~90% of the master data module, integrated REST APIs with application interfaces, and improved usability by refactoring legacy layouts into reusable SCSS components. Collaborated closely with product owners and stakeholders to translate business needs into functionality.',
    stack: ['Angular', 'TypeScript', 'REST APIs'],
    brandColor: '#D83100',
    brandColorSecondary: '#FF7A3D'
  },
  {
    index: '03',
    company: 'jrcz',
    role: 'Software Engineer',
    duration: 'Feb 2024 - Jul 2024',
    description:
      'Built the Digital Anatomy learning platform: a two-system educational app combining an interactive Unreal Engine 3D front end with a Django web back end. Designed relational database models for anatomical reference data and quizzes, implemented two-way REST API/JSON data exchange between the systems, and wrote unit and integration tests. Collaborated with nursing educators and documented the architecture with C4 diagrams.',
    stack: ['Python', 'Django', 'Unreal Engine', 'SQLite'],
    brandColor: '#75177A',
    brandColorSecondary: '#C347C8'
  },
  {
    index: '04',
    company: 'digital workstore',
    role: 'Full-stack Developer',
    duration: 'Sep 2022 - Feb 2023',
    description:
      'Contributed to Plingspot, a SaaS business management platform for hospitality companies. Built analytics dashboards with Vue, ApexCharts, PHP and Laravel to visualise Wi-Fi connections, NFC/QR interactions and service usage. Developed backend queries and API integrations to transform MySQL data for reporting, and implemented cross-location comparison dashboards.',
    stack: ['Vue', 'PHP', 'Laravel', 'MySQL', 'ApexCharts'],
    brandColor: '#1a6e3c',
    brandColorSecondary: '#4dc47d'
  }
]

const activeExperienceId = ref(experiences[0].company)

const activeExperience = computed(() => {
  return (
    experiences.find((experience) => experience.company === activeExperienceId.value) ??
    experiences[0]
  )
})

function selectExperience(company: string) {
  activeExperienceId.value = company
}
</script>
<style scoped>
.experience-section {
  position: relative;
  overflow: hidden;
  padding: clamp(2rem, 5vw, 4.5rem);
  color: #f4f0ea;
  background: linear-gradient(
      115deg,
      rgba(15, 13, 12, 0.9),
      color-mix(in srgb, black 10%, transparent) 48%,
      rgba(12, 11, 10, 0.92)
    ),
    #181512;
}

.experience-section::before,
.experience-section::after {
  position: absolute;
  inset: 0;
  pointer-events: none;
  content: '';
}

.experience-section::before {
  opacity: 0.55;
  background-image: linear-gradient(rgba(244, 240, 234, 0.11) 1px, transparent 1px),
    linear-gradient(90deg, rgba(244, 240, 234, 0.11) 1px, transparent 1px),
    repeating-linear-gradient(
      135deg,
      transparent 0,
      transparent 42px,
      color-mix(in srgb, var(--active-brand-color) 16%, transparent) 43px,
      transparent 44px
    );
  background-size:
    72px 72px,
    72px 72px,
    168px 168px;
  mask-image: linear-gradient(90deg, rgba(0, 0, 0, 0.88), rgba(0, 0, 0, 0.28) 72%, transparent);
}

.experience-section::after {
  opacity: 0.62;
  background: linear-gradient(
      90deg,
      transparent 0 20%,
      color-mix(in srgb, var(--active-brand-color) 22%, transparent) 20% 20.15%,
      transparent 20.15%
    ),
    linear-gradient(
      90deg,
      transparent 0 58%,
      rgba(244, 240, 234, 0.16) 58% 58.08%,
      transparent 58.08%
    ),
    linear-gradient(
      135deg,
      transparent 0 64%,
      color-mix(in srgb, var(--active-brand-color) 18%, transparent) 64% 64.2%,
      transparent 64.2%
    );
  mask-image: linear-gradient(180deg, transparent, black 18%, black 78%, transparent);
}

.projects-header,
.projects-layout,
.experience-layout {
  position: relative;
  z-index: 1;
  max-width: 1180px;
  margin: auto;
}

.projects-header {
  max-width: 1180px;
  margin: 0 auto clamp(2.25rem, 5vw, 4.5rem);
}

.section-kicker,
.preview-kicker,
.project-index,
.project-meta,
.experience-desc dt,
.tech-list span {
  font-family: 'Bebas Neue', sans-serif;
  letter-spacing: 0.08em;
}

.section-kicker {
  margin: 0 0 0.6rem;
  color: #c47718;
  font-size: clamp(1rem, 1.4vw, 1.25rem);
}

.header-grid {
  display: grid;
  /* grid-template-columns: minmax(14rem, 0.9fr) minmax(18rem, 1fr); */
  align-items: end;
  /* gap: clamp(1.5rem, 5vw, 5rem); */
}

.header-grid h2 {
  margin: 0;
  font-family: 'Bebas Neue', sans-serif;
  font-size: clamp(4.5rem, 13vw, 11rem);
  line-height: 0.85;
  letter-spacing: 0.02em;
}

.header-grid p {
  max-width: 34rem;
  margin: 0;
  color: rgba(244, 240, 234, 0.68);
  font-family: 'Ramabhadra', sans-serif;
  font-size: clamp(1rem, 1.55vw, 1.35rem);
  line-height: 1.55;
}

.tech-list {
  display: flex;
  flex-wrap: wrap;
  gap: 0.45rem;
  padding-top: 0.35rem;
}

.tech-list span {
  display: inline-flex;
  align-items: center;
  min-height: 2rem;
  padding: 0.35rem 0.7rem;
  border: 1px solid rgba(244, 240, 234, 0.14);
  border-radius: 999px;
  color: rgba(244, 240, 234, 0.72);
  background: rgba(255, 255, 255, 0.04);
  font-size: 0.85rem;
}

.gradient-text {
  background: linear-gradient(
    to right,
    var(--company-brand-color),
    var(--company-brand-color-secondary),
    #f4f2f1
  );
  background-clip: text;
  -webkit-background-clip: text;
  color: transparent;
  -webkit-text-fill-color: transparent;
}

.experience-desc {
  margin: 0;
  color: rgba(244, 240, 234, 0.84);
  font-family: 'Ramabhadra', sans-serif;
  font-size: 1rem;
  line-height: 1.5;
}

.gradient-box {
  background: linear-gradient(to right, rgba(211, 148, 71, 0.4) 0.1%, rgba(196, 119, 24, 0) 40%);
}

.experience-text-clr {
  color: rgba(244, 240, 234, 0.84);
}
</style>
