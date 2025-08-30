<script setup></script>

<template>
  <div id="resume" class="resume">
    <header class="resume-header">
      <h1>Jullian Quiambao</h1>
      <p>Email: jullianq.dev@gmail.com | Phone: 09123456789</p>
    </header>

    <section class="resume-section resume-contact">
      <h2>Contact Information</h2>
      <ul>
        <li>Email: jullianq.dev@gmail.com</li>
        <li>Phone: 09123456789</li>
      </ul>
    </section>

    <section class="resume-section resume-summary">
      <h2>Summary</h2>
      <p>
        A highly motivated and results-driven individual with a passion for full-stack development.
        Skilled in creating responsive, user-friendly web applications.
      </p>
    </section>

    <section class="resume-section resume-education">
      <h2>Education</h2>
      <div v-for="(degree, index) in education" :key="index" class="resume-item">
        <h3>{{ degree.title }}</h3>
        <p>{{ degree.school }} | {{ degree.year }}</p>
      </div>
    </section>

    <section class="resume-section resume-work">
      <h2>Work Experience</h2>
      <div v-for="(job, index) in work" :key="index" class="resume-item">
        <h3>{{ job.title }}</h3>
        <p>{{ job.company }} | {{ job.year }}</p>
        <ul>
          <li v-for="(task, taskIndex) in job.tasks" :key="taskIndex">{{ task }}</li>
        </ul>
      </div>
    </section>

    <section class="resume-section resume-skills">
      <h2>Skills</h2>
      <ul>
        <li>HTML5/CSS3</li>
        <li>JavaScript</li>
        <li>TypeScript</li>
        <li>Vue.js</li>
        <li>Express.js</li>
        <li>Git</li>
        <li>Linux</li>
      </ul>
    </section>

    <footer class="resume-footer">
      <p>© 2025 Jullian Quiambao. All rights reserved.</p>
    </footer>
  </div>
</template>

<script>
export default {
  name: 'Resume',
  data() {
    return {
      education: [
        {
          title: 'Bachelor of Science in Information Technology',
          school: 'Holy Angel University',
          year: '2022 - Present',
        },
      ],
      work: [
        {
          title: 'Back-end Developer',
          company: 'Facts Inc.',
          year: '2021 - Present',
          tasks: [
            'Developed responsive web applications using Vue.js and JavaScript.',
            'Collaborated with backend developers to ensure seamless integration.',
          ],
        },
      ],
    }
  },
}
</script>

<style scoped>
.resume {
  font-family: Arial, sans-serif;
}

.resume-header {
  text-align: center;
  margin-bottom: 20px;
}

.resume-section {
  margin-bottom: 30px;
}

.resume-item {
  margin-bottom: 15px;
}

.resume-footer {
  text-align: center;
  color: #666;
}
</style>
