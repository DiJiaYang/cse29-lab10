# My Webpage

Here is some **bold text**, *italic text*, and <u>underlined text</u>.

Check this thing [Youtube](https://www.youtube.com/watch?v=dQw4w9WgXcQ)

![Animated GIF](./anim.gif)

<button id="fun-btn" type="button">Click me ✨</button>
<p id="fun-msg"></p>

<script>
  const btn = document.getElementById("fun-btn");
  const msg = document.getElementById("fun-msg");
  const lines = ["Awesome! 🎉", "Cool! 🚀"];
  let n = 0;

  btn.addEventListener("click", () => {
    msg.textContent = lines[n % lines.length];
    n++;
  });
</script>
