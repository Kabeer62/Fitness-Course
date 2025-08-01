<script setup>
defineProps({
  handleChangeDisplay: Function
})
</script>

<template>
  <section id="welcome">
    <div class="benefits">
      <h2>
        Achieve Your Fitness Goals<br />
        with Our Proven Program
      </h2>
      <div>
        <p>✅ Follow a structured, results-driven training plan.</p>
        <p>✅ Improve your fitness, health, strength, and physique.</p>
        <p>✅ Gain valuable knowledge about gym techniques and training.</p>
      </div>
    </div>
    <div>
      <h3>The Training Plan</h3>
      <p>
        This program utilizes the <strong>Bro Split</strong> methodology for optimal results.
      </p>
      <h5><i>Push &rarr; Pull &rarr; Legs &rarr; Repeat</i></h5>
    </div>
    <div class="card">
      <h3>🔥 Your Challenge</h3>
      <p>
        Complete every workout and monitor your progress throughout the journey.
      </p>
      <p>Are you ready to begin?</p>
      <button @click="() => handleChangeDisplay(2)">Start Now &rarr;</button>
    </div>
  </section>
</template>

<style scoped>
#welcome {
  background: linear-gradient(135deg, #e0e0e0 60%, #f8fafc 100%);
  display: grid;
  gap: 2.5rem;
  max-width: 900px;
  margin: 0 auto;
  margin-top: -2rem;
  margin-bottom: -2rem;
  padding: 3rem 1.5rem;
  border-radius: 1.5rem;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.08);
}

@media (min-width: 768px) {
  #welcome {
    grid-template-columns: 1fr 1fr;
    align-items: start;
  }

  #welcome .card {
    grid-column: 1 / -1;
  }
}

.benefits h2 {
  font-size: 2.2rem;
  line-height: 1.2;
  color: #1e293b;
  margin-bottom: 1.2rem;
  font-weight: 700;
}

.benefits p {
  display: flex;
  align-items: center;
  font-size: 1.08rem;
  line-height: 1.7;
  color: #475569;
  margin-bottom: 0.6rem;
  background: rgba(255, 255, 255, 0.7);
  border-radius: 0.5rem;
  padding: 0.4rem 0.8rem;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.03);
}

.benefits p::before {
  margin-right: 0.5rem;
}

#welcome>div:nth-child(2) h3 {
  font-size: 1.7rem;
  color: #0f172a;
  margin-bottom: 0.8rem;
  font-weight: 600;
}

#welcome>div:nth-child(2) p {
  font-size: 1.05rem;
  color: #334155;
  margin-bottom: 0.6rem;
}

#welcome>div:nth-child(2) p strong {
  color: #1e293b;
}

#welcome>div:nth-child(2) h5 {
  font-size: 1.05rem;
  color: #64748b;
  font-style: italic;
  margin-top: 0.6rem;
  letter-spacing: 0.5px;
}

.card {
  background: linear-gradient(120deg, #d0d0d0 70%, #5c5c5ca2 100%);
  border-radius: 1rem;
  padding: 2.5rem 2rem;
  box-shadow: 0 6px 24px rgba(0, 0, 0, 0.07);
  transition: transform 0.25s cubic-bezier(.4, 0, .2, 1), box-shadow 0.25s cubic-bezier(.4, 0, .2, 1);
  border: 1px solid #bae6fd;
}

.card:hover {
  transform: translateY(-1px) scale(1.02);
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.13);
}

.card h3 {
  font-size: 1.6rem;
  color: #0369a1;
  margin-bottom: 1.1rem;
  font-weight: 700;
}

.card p {
  font-size: 1.08rem;
  color: #334155;
  margin-bottom: 1.1rem;
}

.card button {
  background: linear-gradient(90deg, #0ea5e9 60%, #38bdf8 100%);
  color: #fff;
  font-size: 1.1rem;
  font-weight: 600;
  padding: 0.7rem 2rem;
  border: none;
  border-radius: 0.6rem;
  cursor: pointer;
  box-shadow: 0 2px 8px rgba(14, 165, 233, 0.12);
  transition: background 0.2s, transform 0.2s;
}

.card button:hover {
  background: linear-gradient(90deg, #0284c7 60%, #0ea5e9 100%);
  transform: translateY(-2px) scale(1.04);
}
</style>