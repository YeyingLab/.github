<div align="center">

<img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/banner.jpg" alt="YeyingLab: Game World Models" width="100%">

**Real-time interactive game world models.** *Press a key, and the model draws the next frame of the game world.*

YeyingLab is led by [Yeying Jin](https://jinyeying.github.io/) · [🤗 Hugging Face](https://huggingface.co/collections/yeyingjin/yeyinglab) · 📢 We're hiring research interns: [Join us](mailto:jinyeying715@gmail.com)

[Agentic gameplay](#agentic-gameplay-and-real-time-world-editing) · [Action & language control](#spatially-consistent-action-and-language-control) · [NPC behavior](#state-aware-gameplay-and-npc-behavior) · [Collaborations](#open-source-collaborations) · [Agentic video](#beyond-games-agentic-video) · [Video generation](#beyond-games-controllable-video-generation) · [Virtual try-on](#beyond-games-virtual-try-on) · [High-res images](#beyond-games-high-resolution-images) · [Surveys & benchmarks](#surveys-and-benchmarks) · [Night, weather & shadow](#night-weather-and-shadow)

**32 projects · 33 papers · 29 open-source codebases · 14 models · 12 datasets · 3 demos**

<a href="https://huggingface.co/collections/yeyingjin/yeyinglab"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/sumhfdl-data-yeyinglab.svg" alt="Total Hugging Face dataset downloads"></a> <a href="https://huggingface.co/collections/yeyingjin/yeyinglab"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/sumhfdl-model-yeyinglab.svg" alt="Total Hugging Face model downloads"></a> <a href="https://github.com/YeyingLab"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/orgstars-yeyinglab.svg" alt="Total GitHub stars"></a> <a href="https://huggingface.co/collections/yeyingjin/yeyinglab"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/sumhfpaper-yeyinglab.svg" alt="Total Hugging Face paper upvotes"></a>

</div>

https://github.com/user-attachments/assets/e070b091-178b-4faf-be39-83f433563232

## Agentic gameplay and real-time world editing

<table>
<tr>
<td width="50%" valign="top">
<a href="https://yeyinglab.github.io/MaLiang/"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/assets/maliang.gif" width="100%" alt="MaLiang demo"></a>
<p><b>MaLiang</b> — Paint a map, and the world follows.</p>
<p>A 4-step causal video model streams the game world in real time.</p>
<p><a href="https://arxiv.org/abs/2611.35782">arXiv</a> · <a href="https://yeyinglab.github.io/MaLiang/">Project</a> · <a href="https://huggingface.co/papers/2611.35782"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfpaper-2611.35782.svg" alt="Hugging Face paper upvotes" align="absmiddle"></a> · <a href="https://github.com/YeyingLab/MaLiang"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-yeyinglab-maliang.svg" alt="GitHub stars" align="absmiddle"></a> · <a href="https://huggingface.co/YeyingLab/MaLiang"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfdl-model-yeyinglab-maliang.svg" alt="Hugging Face model downloads" align="absmiddle"></a> · <a href="https://huggingface.co/datasets/YeyingLab/MaLiang-Data"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfdl-data-yeyinglab-maliang-data.svg" alt="Hugging Face dataset downloads" align="absmiddle"></a></p>
</td>
<td width="50%" valign="top">
<a href="https://wyzardwu.github.io/wizard/"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/assets/wizard.gif" width="100%" alt="Wizard demo"></a>
<p><b>Wizard</b> — Manipulates any world in real time.</p>
<p>Describe an edit in plain language; a video model renders it at 20 FPS in 2 steps.</p>
<p><a href="https://arxiv.org/abs/2610.40339">arXiv</a> · <a href="https://wyzardwu.github.io/wizard/">Project</a> · <a href="https://huggingface.co/papers/2610.40339"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfpaper-2610.40339.svg" alt="Hugging Face paper upvotes" align="absmiddle"></a> · <a href="https://github.com/YeyingLab/Wizard"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-yeyinglab-wizard.svg" alt="GitHub stars" align="absmiddle"></a> · <a href="https://huggingface.co/YeyingLab/Wizard"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfdl-model-yeyinglab-wizard.svg" alt="Hugging Face model downloads" align="absmiddle"></a> · <a href="https://huggingface.co/datasets/YeyingLab/wizard"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfdl-data-yeyinglab-wizard.svg" alt="Hugging Face dataset downloads" align="absmiddle"></a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://yeyinglab.github.io/UnboundRun/"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/assets/unboundrun.gif" width="100%" alt="UnboundRun demo"></a>
<p><b>UnboundRun</b> — Renders endless parkour at 40 fps.</p>
<p>Every frame is generated live, in many art styles.</p>
<p><a href="https://arxiv.org/abs/2612.02942">arXiv</a> · <a href="https://yeyinglab.github.io/UnboundRun/">Project</a> · <a href="https://huggingface.co/papers/2612.02942"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfpaper-2612.02942.svg" alt="Hugging Face paper upvotes" align="absmiddle"></a> · <a href="https://github.com/YeyingLab/UnboundRun"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-yeyinglab-unboundrun.svg" alt="GitHub stars" align="absmiddle"></a> · <a href="https://huggingface.co/YeyingLab/UnboundRun">🤗 Model</a> · <a href="https://huggingface.co/datasets/YeyingLab/UnboundRun-data"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfdl-data-yeyinglab-unboundrun-data.svg" alt="Hugging Face dataset downloads" align="absmiddle"></a></p>
</td>
<td width="50%" valign="top">
<a href="https://yeyinglab.github.io/GameCrafter/"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/assets/gamecrafter.gif" width="100%" alt="GameCrafter demo"></a>
<p><b>GameCrafter</b> — Builds worlds from a prompt.</p>
<p>Coding agents build a playable multi-gameplay 3D world; best overall score (87.77) on ten tasks.</p>
<p><a href="https://arxiv.org/abs/2612.31544">arXiv</a> · <a href="https://yeyinglab.github.io/GameCrafter/">Project</a> · <a href="https://huggingface.co/papers/2612.31544"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfpaper-2612.31544.svg" alt="Hugging Face paper upvotes" align="absmiddle"></a> · <a href="https://github.com/YeyingLab/GameCrafter"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-yeyinglab-gamecrafter.svg" alt="GitHub stars" align="absmiddle"></a> · <a href="https://huggingface.co/datasets/YeyingLab/GameCrafter"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfdl-data-yeyinglab-gamecrafter.svg" alt="Hugging Face dataset downloads" align="absmiddle"></a></p>
</td>
</tr>
<tr>
<td width="50%" valign="middle">
<a href="https://jimntu.github.io/gamedirector/"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/assets/gamedirector.gif" width="100%" alt="GameDirector demo"></a>
</td>
<td width="50%" valign="middle">
<p><b>GameDirector</b> — Splits logic from rendering.</p>
<p>An agent runs the rules, states and NPC tactics while a world model renders them: boss action quality +39.9%. ICLR 2027.</p>
<p><a href="https://arxiv.org/abs/2609.25652">arXiv</a> · <a href="https://jimntu.github.io/gamedirector/">Project</a> · <a href="https://huggingface.co/papers/2609.25652"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfpaper-2609.25652.svg" alt="Hugging Face paper upvotes" align="absmiddle"></a> · <a href="https://github.com/YeyingLab/GameDirector"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-yeyinglab-gamedirector.svg" alt="GitHub stars" align="absmiddle"></a> · <a href="https://huggingface.co/YeyingLab/GameDirector"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfdl-model-yeyinglab-gamedirector.svg" alt="Hugging Face model downloads" align="absmiddle"></a> · <a href="https://huggingface.co/datasets/YeyingLab/GameDirector-Training-Data"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfdl-data-yeyinglab-gamedirector-training-data.svg" alt="Hugging Face dataset downloads" align="absmiddle"></a></p>
</td>
</tr>
</table>

## Spatially consistent action and language control

<table>
<tr>
<td width="50%" valign="top">
<a href="https://yeyinglab.github.io/SCOPE/"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/assets/scope.gif" width="100%" alt="SCOPE demo"></a>
<p><b>SCOPE</b> — Learns first-person action control.</p>
<p>An FPS world model trained on CrossFPS, the first multi-game FPS dataset: 69K clips, 7 titles, 10-DoF controls.</p>
<p><a href="https://arxiv.org/abs/2605.23345">arXiv</a> · <a href="https://yeyinglab.github.io/SCOPE/">Project</a> · <a href="https://huggingface.co/papers/2605.23345"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfpaper-2605.23345.svg" alt="Hugging Face paper upvotes" align="absmiddle"></a> · <a href="https://github.com/YeyingLab/SCOPE"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-yeyinglab-scope.svg" alt="GitHub stars" align="absmiddle"></a> · <a href="https://huggingface.co/YeyingLab/SCOPE"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfdl-model-yeyinglab-scope.svg" alt="Hugging Face model downloads" align="absmiddle"></a> · <a href="https://huggingface.co/collections/zizhaotong/crossfps"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfdl-data-collection-zizhaotong-crossfps.svg" alt="Hugging Face dataset downloads" align="absmiddle"></a></p>
</td>
<td width="50%" valign="top">
<a href="https://yeyinglab.github.io/ActionRoPE/"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/assets/actionrope.gif" width="100%" alt="ActionRoPE demo"></a>
<p><b>ActionRoPE</b> — Keeps revisited scenes stable.</p>
<p>Actions become world-coordinate rotary positions: 66% less revisit drift, on 1.3B–33B backbones. ICLR 2027.</p>
<p><a href="https://arxiv.org/abs/2610.25861">arXiv</a> · <a href="https://yeyinglab.github.io/ActionRoPE/">Project</a> · <a href="https://huggingface.co/papers/2610.25861"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfpaper-2610.25861.svg" alt="Hugging Face paper upvotes" align="absmiddle"></a> · <a href="https://github.com/YeyingLab/ActionRoPE"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-yeyinglab-actionrope.svg" alt="GitHub stars" align="absmiddle"></a> · <a href="https://huggingface.co/YeyingLab/ActionRoPE">🤗 Model</a> · <a href="https://huggingface.co/spaces/hugging-apps/actionrope">🤗 Demo</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://yeyinglab.github.io/H3-World/"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/assets/h3world.gif" width="100%" alt="H3-World demo"></a>
<p><b>H3-World</b> — Turns language into world control.</p>
<p>A video model's language understanding drives character and camera control, training only 0.199% of parameters. ICLR 2027.</p>
<p><a href="https://arxiv.org/abs/2609.01560">arXiv</a> · <a href="https://yeyinglab.github.io/H3-World/">Project</a> · <a href="https://huggingface.co/papers/2609.01560"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfpaper-2609.01560.svg" alt="Hugging Face paper upvotes" align="absmiddle"></a> · <a href="https://github.com/YeyingLab/H3-World"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-yeyinglab-h3-world.svg" alt="GitHub stars" align="absmiddle"></a> · <a href="https://huggingface.co/DANNY621/H3-World"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfdl-model-danny621-h3-world.svg" alt="Hugging Face model downloads" align="absmiddle"></a> · <a href="https://huggingface.co/spaces/hugging-apps/h3-world-action-demo">🤗 Demo</a></p>
</td>
<td width="50%" valign="top">
<a href="https://matrixteam-ai.github.io/pages/Incanation"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/assets/incantation.gif" width="100%" alt="Incantation demo"></a>
<p><b>Incantation</b> — Commands many characters in plain language.</p>
<p>Language replaces action IDs: 89% cross-entity transfer success vs. 43% for action-ID baselines.</p>
<p><a href="https://arxiv.org/abs/2605.18601">arXiv</a> · <a href="https://matrixteam-ai.github.io/pages/Incanation">Project</a> · <a href="https://huggingface.co/papers/2605.18601"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfpaper-2605.18601.svg" alt="Hugging Face paper upvotes" align="absmiddle"></a> · <a href="https://github.com/zhushangwen/Incantation"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-zhushangwen-incantation.svg" alt="GitHub stars" align="absmiddle"></a> · <a href="https://huggingface.co/MatrixTeam/Incantation_preview_margit">🤗 Model</a> · <a href="https://huggingface.co/datasets/MatrixTeam/incantation-elden-ring-scenes"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfdl-data-matrixteam-incantation-elden-ring-scenes.svg" alt="Hugging Face dataset downloads" align="absmiddle"></a> · <a href="https://huggingface.co/datasets/MatrixTeam/incantation_pro_dataset"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfdl-prodata-matrixteam-incantation_pro_dataset.svg" alt="Hugging Face dataset downloads (pro)" align="absmiddle"></a> · <a href="https://www.reactor.inc/incantation">Demo</a></p>
</td>
</tr>
</table>

## State-aware gameplay and NPC behavior

<table>
<tr>
<td width="50%" valign="top">
<a href="https://yeyinglab.github.io/WorldMind/"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/assets/worldmind.gif" width="100%" alt="WorldMind demo"></a>
<p><b>WorldMind</b> — Makes NPCs reason, then act.</p>
<p>The first decoupled world model for NPC behavior, from understanding to generation; preferred ~70% of the time. AAAI 2027.</p>
<p><a href="https://arxiv.org/abs/2608.21439">arXiv</a> · <a href="https://yeyinglab.github.io/WorldMind/">Project</a> · <a href="https://huggingface.co/papers/2608.21439"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfpaper-2608.21439.svg" alt="Hugging Face paper upvotes" align="absmiddle"></a> · <a href="https://github.com/YeyingLab/WorldMind"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-yeyinglab-worldmind.svg" alt="GitHub stars" align="absmiddle"></a></p>
</td>
<td width="50%" valign="top">
<a href="https://yeyinglab.github.io/ReactiveGWM/"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/assets/reactivegwm.gif" width="100%" alt="ReactiveGWM demo"></a>
<p><b>ReactiveGWM</b> — Lets NPCs react to players.</p>
<p>Assign player or NPC roles to any character at start; one model simulates player moves and reactive NPC responses. ICLR 2027.</p>
<p><a href="https://arxiv.org/abs/2605.15256">arXiv</a> · <a href="https://yeyinglab.github.io/ReactiveGWM/">Project</a> · <a href="https://huggingface.co/papers/2605.15256"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfpaper-2605.15256.svg" alt="Hugging Face paper upvotes" align="absmiddle"></a> · <a href="https://github.com/YeyingLab/ReactiveGWM"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-yeyinglab-reactivegwm.svg" alt="GitHub stars" align="absmiddle"></a> · <a href="https://huggingface.co/YeyingLab/ReactiveGWM-v2-Models"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfdl-model-yeyinglab-reactivegwm-v2-models.svg" alt="Hugging Face model downloads" align="absmiddle"></a> · <a href="https://huggingface.co/datasets/YeyingLab/ReactiveGWM-v2-Datasets"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfdl-data-yeyinglab-reactivegwm-v2-datasets.svg" alt="Hugging Face dataset downloads" align="absmiddle"></a></p>
</td>
</tr>
<tr>
<td width="50%" valign="middle">
<a href="https://jimntu.github.io/stateplay_page/"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/assets/stateplay.gif" width="100%" alt="StatePlay demo"></a>
</td>
<td width="50%" valign="middle">
<p><b>StatePlay</b> — Models frames and game states.</p>
<p>Health, meters and timers stay consistent with every frame: +18.6% mechanics fidelity.</p>
<p><a href="https://arxiv.org/abs/2607.26754">arXiv</a> · <a href="https://jimntu.github.io/stateplay_page/">Project</a> · <a href="https://huggingface.co/papers/2607.26754"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfpaper-2607.26754.svg" alt="Hugging Face paper upvotes" align="absmiddle"></a> · <a href="https://github.com/YeyingLab/StatePlay"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-yeyinglab-stateplay.svg" alt="GitHub stars" align="absmiddle"></a> · <a href="https://huggingface.co/YeyingLab/StatePlay"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfdl-model-yeyinglab-stateplay.svg" alt="Hugging Face model downloads" align="absmiddle"></a> · <a href="https://huggingface.co/datasets/YeyingLab/StatePlay-Dataset"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfdl-data-yeyinglab-stateplay-dataset.svg" alt="Hugging Face dataset downloads" align="absmiddle"></a></p>
</td>
</tr>
</table>

## Open-source collaborations

<table>
<tr>
<td width="50%" valign="top">
<a href="https://openenvision.org/GameMap/"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/assets/gamemap.jpg" width="100%" alt="GameMap website"></a>
<p><b>GameMap</b> — An atlas for building games with AI.</p>
<p>1,800+ games, 900+ of them playable, with source code, developer tools and research papers.</p>
<p><a href="https://openenvision.org/GameMap/">Project</a></p>
</td>
<td width="50%" valign="top">
<a href="https://openenvision.org/WorldFoundry"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/assets/worldfoundry.jpg" width="100%" alt="WorldFoundry demo"></a>
<p><b>WorldFoundry</b> — Runs and evaluates any world model.</p>
<p>270 models, 74 benchmarks and 62 metrics in one framework. #2 on HF Daily Papers.</p>
<p><a href="https://arxiv.org/abs/2611.10771">arXiv</a> · <a href="https://openenvision.org/WorldFoundry">Project</a> · <a href="https://openenvision.github.io/WorldFoundry/docs">Docs</a> · <a href="https://huggingface.co/papers/2611.10771"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfpaper-2611.10771.svg" alt="Hugging Face paper upvotes" align="absmiddle"></a> · <a href="https://github.com/OpenEnvision/WorldFoundry"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-openenvision-worldfoundry.svg" alt="GitHub stars" align="absmiddle"></a></p>
</td>
</tr>
<tr>
<td width="50%" valign="middle">
<a href="https://openenvision.org/WorldAtlas"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/assets/worldatlas.jpg" width="100%" alt="WorldAtlas benchmark"></a>
</td>
<td width="50%" valign="middle">
<p><b>WorldAtlas</b> — Tests whether generated worlds hold together.</p>
<p>5,000 core world specs and 113 leaderboard runs across 44 models and variants: quality, consistency, physics and control.</p>
<p><a href="https://arxiv.org/abs/2612.29238">arXiv</a> · <a href="https://openenvision.org/WorldAtlas">Project</a> · <a href="https://worldatlas.worldatlas-site.workers.dev/leaderboard/">Leaderboard</a> · <a href="https://huggingface.co/papers/2612.29238"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfpaper-2612.29238.svg" alt="Hugging Face paper upvotes" align="absmiddle"></a> · <a href="https://github.com/OpenEnvision/WorldAtlas"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-openenvision-worldatlas.svg" alt="GitHub stars" align="absmiddle"></a> · <a href="https://huggingface.co/datasets/OpenEnvisionLab/WorldAtlas"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfdl-data-openenvisionlab-worldatlas.svg" alt="Hugging Face dataset downloads" align="absmiddle"></a></p>
</td>
</tr>
</table>

## Beyond games: agentic video

<table>
<tr>
<td width="50%" valign="top">
<a href="https://yeyinglab.github.io/StoryEngine/"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/assets/storyengine.gif" width="100%" alt="StoryEngine demo"></a>
<p><b>StoryEngine</b> — Turns a story into a multi-shot video.</p>
<p>Every shot is grounded in an explicit story state.</p>
<p><a href="https://arxiv.org/abs/2609.33627">arXiv</a> · <a href="https://yeyinglab.github.io/StoryEngine/">Project</a> · <a href="https://huggingface.co/papers/2609.33627"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfpaper-2609.33627.svg" alt="Hugging Face paper upvotes" align="absmiddle"></a> · <a href="https://github.com/YeyingLab/StoryEngine"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-yeyinglab-storyengine.svg" alt="GitHub stars" align="absmiddle"></a></p>
</td>
<td width="50%" valign="top">
<a href="https://yeyinglab.github.io/VAgentX-Bench/"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/assets/vagentx.gif" width="100%" alt="VAgentX demo"></a>
<p><b>VAgentX</b> — Judges how a video agent works, not just its final film.</p>
<p>A benchmark of 150 tasks and 30 films to repair: generation, tool failures and hidden defects.</p>
<p><a href="https://arxiv.org/abs/2612.37373">arXiv</a> · <a href="https://yeyinglab.github.io/VAgentX-Bench/">Project</a> · <a href="https://huggingface.co/papers/2612.37373"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfpaper-2612.37373.svg" alt="Hugging Face paper upvotes" align="absmiddle"></a> · <a href="https://github.com/YeyingLab/VAgentX-Bench">Code</a></p>
</td>
</tr>
</table>

## Beyond games: controllable video generation

<table>
<tr>
<td width="50%" valign="top">
<a href="https://yyang181.github.io/LatentDance/"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/assets/latentdance.gif" width="100%" alt="LatentDance demo"></a>
<p><b>LatentDance</b> — Makes any character dance from one image.</p>
<p>Identity is warped in latent space, not in pixels, so tails and wings move with the body. SIGGRAPH Asia 2026.</p>
<p><a href="https://github.com/yyang181/LatentDance/blob/main/assets/paper/LatentDance_paper.pdf">Paper</a> · <a href="https://yyang181.github.io/LatentDance/">Project</a> · <a href="https://github.com/yyang181/LatentDance"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-yyang181-latentdance.svg" alt="GitHub stars" align="absmiddle"></a> · <a href="https://huggingface.co/yyang181/LatentDance">🤗 Model</a></p>
</td>
<td width="50%" valign="top">
<a href="https://hanbin92381.github.io/SwiftCam/"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/assets/swiftcam.gif" width="100%" alt="SwiftCam demo: one source video and three retakes"></a>
<p><b>SwiftCam</b> — Retakes a fast scene from another moving camera.</p>
<p>Every frame stays in sync with the source video; built on SyncMotion, a new set of 14,136 multi-camera events.</p>
<p><a href="https://arxiv.org/abs/2612.32054">arXiv</a> · <a href="https://hanbin92381.github.io/SwiftCam/">Project</a> · <a href="https://huggingface.co/papers/2612.32054">🤗 Paper</a> · <a href="https://github.com/hanbin92381/SwiftCam"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-hanbin92381-swiftcam.svg" alt="GitHub stars" align="absmiddle"></a> · <a href="https://huggingface.co/hanbin92381/SwiftCam">🤗 Model</a> · <a href="https://huggingface.co/datasets/hanbin92381/SyncMotion"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfdl-data-hanbin92381-syncmotion.svg" alt="Hugging Face dataset downloads" align="absmiddle"></a></p>
</td>
</tr>
<tr>
<td width="50%" valign="middle">
<a href="https://github.com/YinHan-Zhang/MagicPrompt"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/assets/magicprompt.jpg" width="100%" alt="MagicPrompt: ultra-lightweight prompt tuning for video generation"></a>
</td>
<td width="50%" valign="middle">
<p><b>MagicPrompt</b> — Adapts a video model by training under 1% of its parameters.</p>
<p>Soft prompts inside attention steer text-, image- and control-to-video generation. ECCV 2026.</p>
<p><a href="https://arxiv.org/abs/2607.14595">arXiv</a> · <a href="https://github.com/YinHan-Zhang/MagicPrompt"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-yinhan-zhang-magicprompt.svg" alt="GitHub stars" align="absmiddle"></a></p>
</td>
</tr>
</table>

## Beyond games: virtual try-on

<table>
<tr>
<td width="50%" valign="top">
<a href="https://yeyinglab.github.io/BooM-VVT/"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/assets/boomvvt.gif" width="100%" alt="BooM-VVT demo"></a>
<p><b>BooM-VVT</b> — Tries on clothes in video, no masks needed.</p>
<p>Works for any garment across a whole video, trained with image-level pseudo data. ACM MM 2026.</p>
<p><a href="https://arxiv.org/abs/2609.04120">arXiv</a> · <a href="https://yeyinglab.github.io/BooM-VVT/">Project</a> · <a href="https://huggingface.co/papers/2609.04120"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfpaper-2609.04120.svg" alt="Hugging Face paper upvotes" align="absmiddle"></a> · <a href="https://github.com/YeyingLab/BooM-VVT"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-yeyinglab-boom-vvt.svg" alt="GitHub stars" align="absmiddle"></a> · <a href="https://huggingface.co/zwpro/boomvvt"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfdl-model-zwpro-boomvvt.svg" alt="Hugging Face model downloads" align="absmiddle"></a> · <a href="https://huggingface.co/datasets/zwpro/OmniView"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfdl-data-zwpro-omniview.svg" alt="Hugging Face dataset downloads" align="absmiddle"></a> · <a href="https://huggingface.co/spaces/hugging-apps/boom-vvt">🤗 Demo</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/YeyingLab/UniFit"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/assets/unifit.gif" width="100%" alt="UniFit demo"></a>
<p><b>UniFit</b> — Handles every try-on task in one model.</p>
<p>Multi-garment, model-to-model and model-free try-on, aligned by a multimodal LLM. AAAI 2026.</p>
<p><a href="https://arxiv.org/abs/2511.15831">arXiv</a> · <a href="https://ojs.aaai.org/index.php/AAAI/article/view/38279">Paper</a> · <a href="https://huggingface.co/papers/2511.15831"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfpaper-2511.15831.svg" alt="Hugging Face paper upvotes" align="absmiddle"></a> · <a href="https://github.com/YeyingLab/UniFit"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-yeyinglab-unifit.svg" alt="GitHub stars" align="absmiddle"></a> · <a href="https://huggingface.co/zwpro/UniFit"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfdl-model-zwpro-unifit.svg" alt="Hugging Face model downloads" align="absmiddle"></a></p>
</td>
</tr>
</table>

## Beyond games: high-resolution images

<table>
<tr>
<td width="50%" valign="middle">
<a href="https://github.com/YeyingLab/LoopHR"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/assets/loophr.jpg" width="100%" alt="LoopHR results from 2K to 6K"></a>
</td>
<td width="50%" valign="middle">
<p><b>LoopHR</b> — Turns a 512-px model into a 4K generator.</p>
<p>Training-free; extra loop passes go only where detail is still missing. Up to 3.66× faster than DemoFusion at 4K.</p>
<p><a href="https://arxiv.org/abs/2612.09152">arXiv</a> · <a href="https://loophr.github.io/">Project</a> · <a href="https://huggingface.co/papers/2612.09152"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfpaper-2612.09152.svg" alt="Hugging Face paper upvotes" align="absmiddle"></a> · <a href="https://github.com/YeyingLab/LoopHR"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-yeyinglab-loophr.svg" alt="GitHub stars" align="absmiddle"></a></p>
</td>
</tr>
</table>

## Surveys and benchmarks

Written with collaborators.

- **AI for Games in the Foundation Model Era** — A survey of six roles for AI in games, from playing and designing to building and testing.<br><a href="https://arxiv.org/abs/2609.16679">arXiv</a> · <a href="https://eurekaleo.github.io/awesome-ai-for-games/">Project</a> · <a href="https://huggingface.co/papers/2609.16679"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfpaper-2609.16679.svg" alt="Hugging Face paper upvotes" align="absmiddle"></a> · <a href="https://github.com/Eurekaleo/awesome-ai-for-games"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-eurekaleo-awesome-ai-for-games.svg" alt="GitHub stars" align="absmiddle"></a>
- **Agentic World Modeling** — A survey of over 400 works, organized by three capability levels and four kinds of laws.<br><a href="https://arxiv.org/abs/2604.22748">arXiv</a> · <a href="https://agentic-world-modeling.xyz/">Project</a> · <a href="https://huggingface.co/papers/2604.22748"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfpaper-2604.22748.svg" alt="Hugging Face paper upvotes" align="absmiddle"></a> · <a href="https://github.com/matrix-agent/awesome-agentic-world-modeling"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-matrix-agent-awesome-agentic-world-modeling.svg" alt="GitHub stars" align="absmiddle"></a>
- **AAAWorld** — How far a single prompt is from a AAA game: a benchmark of 1,001 games with human ratings.<br><a href="https://arxiv.org/abs/2611.38800">arXiv</a> · <a href="https://bench.cardinal-agi.com/aaaworld">Project</a> · <a href="https://huggingface.co/papers/2611.38800"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/hfpaper-2611.38800.svg" alt="Hugging Face paper upvotes" align="absmiddle"></a> · <a href="https://github.com/InfRec-Cardinal/AAAWorld"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-infrec-cardinal-aaaworld.svg" alt="GitHub stars" align="absmiddle"></a>
- **VideoWeaver** — Evaluates and evolves the skills of long-video agents on 285 cases.<br><a href="https://arxiv.org/abs/2606.08091">arXiv</a> · <a href="https://github.com/JianhuiWei7/VideoWeaver"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-jianhuiwei7-videoweaver.svg" alt="GitHub stars" align="absmiddle"></a>

## Night, weather and shadow

Yeying Jin's first-author work on seeing clearly in difficult light and weather.

- **Night enhancement** — Brightens dark areas while suppressing glare and floodlight. ECCV 2022.<br><a href="https://arxiv.org/abs/2207.10564">arXiv</a> · <a href="https://github.com/YeyingLab/night-enhancement"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-yeyinglab-night-enhancement.svg" alt="GitHub stars" align="absmiddle"></a>
- **Nighttime dehazing** — Removes haze and glow from night images. ACM MM 2023.<br><a href="https://arxiv.org/abs/2308.01738">arXiv</a> · <a href="https://github.com/YeyingLab/nighttime_dehaze"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-yeyinglab-nighttime_dehaze.svg" alt="GitHub stars" align="absmiddle"></a>
- **DC-ShadowNet** — Removes hard and soft shadows without paired data. ICCV 2021.<br><a href="https://arxiv.org/abs/2207.10434">arXiv</a> · <a href="https://github.com/YeyingLab/DC-ShadowNet-Hard-and-Soft-Shadow-Removal"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-yeyinglab-dc-shadownet-hard-and-soft-shadow-removal.svg" alt="GitHub stars" align="absmiddle"></a>
- **S-Aware** — Estimates reflectance free of shadows and highlights. AAAI 2023.<br><a href="https://arxiv.org/abs/2211.14751">arXiv</a> · <a href="https://github.com/YeyingLab/S-Aware-network"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-yeyinglab-s-aware-network.svg" alt="GitHub stars" align="absmiddle"></a>
- **DeS3** — Removes self-cast and soft shadows with diffusion. AAAI 2024.<br><a href="https://arxiv.org/abs/2211.08089">arXiv</a> · <a href="https://github.com/YeyingLab/DeS3_Deshadow"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-yeyinglab-des3_deshadow.svg" alt="GitHub stars" align="absmiddle"></a>
- **Fog removal** — Clears dense, uneven fog. ACCV 2022.<br><a href="https://arxiv.org/abs/2210.03061">arXiv</a> · <a href="https://github.com/YeyingLab/FogRemoval"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-yeyinglab-fogremoval.svg" alt="GitHub stars" align="absmiddle"></a>
- **Raindrop Clarity** — 15,186 day and night image sets for raindrop removal. ECCV 2024.<br><a href="https://arxiv.org/abs/2407.16957">arXiv</a> · <a href="https://github.com/YeyingLab/RaindropClarity"><img src="https://raw.githubusercontent.com/YeyingLab/.github/main/profile/badges/stars-yeyinglab-raindropclarity.svg" alt="GitHub stars" align="absmiddle"></a>
