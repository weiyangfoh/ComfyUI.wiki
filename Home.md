<h1>🏞️ Puteri Gunung Ledang – AI Image Generation Project</h1>
<p>Welcome to the documentation for the <strong>Puteri Gunung Ledang</strong> image generation project, developed for the <strong>Young Digital Innovators 2025 (Python Category)</strong>.<br>
This project brings the legendary Malay princess to life using <strong>ComfyUI</strong> and <strong>AI-generated anime-style visuals</strong>.</p>
<hr>
<h2>📖 About the Project</h2>
<p><strong>Puteri Gunung Ledang</strong> is a mystical Malay princess from Malaysian folklore.<br>
We reimagine her story through AI-generated visuals using prompts, scripting, and creative interpretation.</p>
<p>This project:</p>
<ul>
<li>
<p>Tells a short narrative based on the legend</p>
</li>
<li>
<p>Uses a Python script to generate <strong>4 anime-style images</strong> via ComfyUI</p>
</li>
<li>
<p>Applies <strong>random seeds</strong>, structured prompts, and a consistent visual style</p>
</li>
</ul>
<hr>
<h2>📂 Project Structure</h2>
<pre><code class="language-text">Group-Hello-Kitty/
│
├── main.py               # Python script to send prompts to ComfyUI
├── prompts.txt           # 4 positive prompts (anime-style descriptions)
├── story.txt             # Matching narration (used for video subtitles or guidance)
├── workflows/            # Original ComfyUI JSON workflows (1–5)
├── converted/            # Converted prompt-mode JSONs for ComfyUI API
├── output_images/        # Folder where final images will be saved
└── README.md             # Overview and setup instructions
</code></pre>
<hr>
<h2>🖼️ Scenes in the Project</h2>

Scene | Description
-- | --
1 | A Malay princess stands in a glowing forest (Makoto Shinkai style)
2 | A distant view of the majestic Melaka Sultanate palace
3 | An old woman walks through a quiet rainforest (Studio Ghibli style)
4 | A golden bowl filled with royal blood sits on forest grass


<hr>
<h2>🚀 How to Run</h2>
<ol>
<li>
<p>Make sure ComfyUI is running locally at <code inline="">http://127.0.0.1:8188</code></p>
</li>
<li>
<p>Place the <code inline="">Illustrious-XL-v0.1-GUIDED.safetensors</code> in <code inline="">models/checkpoints/</code></p>
</li>
<li>
<p>In terminal:</p>
</li>
</ol>
<pre><code class="language-bash">cd Group-Hello-Kitty
pip install requests
python main.py
</code></pre>
<p>Images will be saved in <code inline="">/output/</code> with filenames like <code inline="">puteri_1.png</code>, <code inline="">puteri_2.png</code>, etc.</p>
<hr>
<h2>👩‍💻 Team</h2>
<p><strong>Team Name:</strong> Hello Kitty<br>
<strong>Category:</strong> Young Digital Innovators 2025 (Python)<br>
<strong>GitHub Repo:</strong> <a href="https://github.com/PenangScienceCluster/python2025">https://github.com/PenangScienceCluster/python2025</a></p>
<hr>
<h2>🎬 Video Output</h2>
<p>Watch our full video combining all four images with narration and background music:<br>
📎 <em>((https://youtu.be/LRnxm0dGxL8?si=xPEkrBBpzfSXWNgZ))</em></p>