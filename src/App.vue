<template>
  <main>
    <header>
      <h1 id="title">Quiz App</h1>
      <input type="text" id="search-input">
    </header>
    <section id="quiz-container">
      <div class="card">
        <div class="card-body">
          <img src="https://images.unsplash.com/photo-1542831371-29b0f74f9713?fm=jpg&q=60&w=3000&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8Nnx8Y29kaW5nfGVufDB8fDB8fHww" alt="Category Image">
          <h2>Programming</h2>
          <p>2 questions</p>
        </div>
      </div>
    </section>
  </main>
</template>

<style scoped>
main{
  max-width: 900px;
  margin: 0 auto;
}

header{
  margin-top: 30px;
  margin-bottom: 10px;
  display: flex;
  align-items: center;
}

#title {
  font-weight: bold;
  margin-right: 30px;
}

#search-input {
  border:none;
  background-color: #c9c9c9d8;
  padding: 10px;
  border-radius: 10px;
}
</style>