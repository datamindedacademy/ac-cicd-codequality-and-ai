---
layout: section
---

# Branching <span class="dm-accent">models</span>

---
layout: default
label: 4 · Branching models
---

# <span class="dm-accent">GitFlow</span> keeps a branch per release stage

```mermaid {scale: 1.05}
%%{init: {'gitGraph': {'rotateCommitLabel': false}}}%%
gitGraph
    commit id: "v1.0" tag: "1.0"
    branch develop
    commit id: "d1"
    branch feature/x
    commit id: "f1"
    commit id: "f2"
    checkout develop
    merge feature/x
    branch release/1.1
    commit id: "rc"
    checkout main
    merge release/1.1 tag: "1.1"
    checkout develop
    merge release/1.1
    checkout main
    branch hotfix
    commit id: "fix"
    checkout main
    merge hotfix tag: "1.1.1"
```

<div class="flow">
<span><b>main</b> released versions only</span><span><b>develop</b> where features come together</span><span><b>feature/...</b> one change</span><span><b>release/...</b> stabilise a version</span><span><b>hotfix</b> urgent fix on a release</span>
</div>

<style>
.flow { display: grid; grid-template-columns: repeat(5, 1fr); gap: 8px; margin-top: 6px; font-size: 13px; color: var(--dm-premium); }
.flow span { padding: 6px 8px; border-radius: 6px; background: var(--dm-surface); line-height: 1.35; }
.flow b { display: block; color: var(--dm-connecting); font-family: monospace; font-size: 13.5px; }
</style>

<!--
Two models in two minutes; you may meet both. GitFlow keeps long-lived branches per release stage. main only ever holds released code, each release tagged with its version number. develop is where finished features come together. Each change gets a feature branch from develop and goes back into develop. When enough is ready, a release branch is cut from develop to stabilise that version: only fixes, no new features. It is merged into main with a version tag, and back into develop so the fixes are not lost. An urgent bug in a released version gets a hotfix branch from main, which goes back into main as a new patch version, and into develop as well. It fits software that ships numbered versions and maintains several of them at once, such as a product or a library. The cost is many long-lived branches and large merges, which the comparison slide comes back to.
-->

---
layout: default
label: 4 · Branching models
---

# <span class="dm-accent">Trunk-based</span>: one main, short branches

```mermaid {scale: 1.3}
%%{init: {'gitGraph': {'rotateCommitLabel': false}}}%%
gitGraph
    commit id: "A"
    branch feature/a
    commit id: "a1"
    checkout main
    merge feature/a
    branch feature/b
    commit id: "b1"
    commit id: "b2"
    checkout main
    merge feature/b
    commit id: "C"
```

- One long-lived branch, `main`; short branches merged back quickly

<!--
Trunk-based is much simpler: there is just main, called the trunk. Every change is a short branch of hours or a few days that goes back into main quickly. Main is always in a state you can use. Large teams doing continuous delivery work like this, and so do many small teams.
-->

---
layout: default
label: 4 · Branching models
---

# Use <span class="dm-accent">trunk-based</span> for scripts and analyses

<DmComparison
  class="mt-2"
  :rows="['Fits', 'Cost']"
  :cols="['GitFlow', 'Trunk-based']"
>
  <template #r0c0>Versioned products, several releases in support</template>
  <template #r0c1>Continuous delivery, scripts, analyses, small teams</template>

  <template #r1c0>Many branches, large merges, more conflicts</template>
  <template #r1c1>Discipline: small changes, review, tests</template>
</DmComparison>

<div class="mt-6"></div>
<ul>
  <li><b>Use trunk-based</b>: short-lived <code>feature/...</code> branches, merged into <code>main</code> often.</li>
  <li>Exists, not in this block: <code>git cherry-pick</code></li>
</ul>

<p class="words"><b>Words you can now use</b> trunk-based · GitFlow · feature branch · short-lived</p>

<style>
.words { font-size: 15px; opacity: 0.9; margin-top: 14px; }
.words b { margin-right: 8px; }
</style>

<!--
The longer a branch lives, the larger the merge and the higher the chance of conflicts. GitFlow accepts that cost to support parallel releases, which analysis and tooling code rarely has. So we recommend trunk-based: small branches, pull main often, merge back quickly, delete branches after merging. Cherry-pick copies a single commit, stash parks uncommitted edits. We name them so you recognise the words; the Pro Git book covers them. A coding assistant will pick a branching approach for you unless you say what you want, so being able to say trunk-based, short-lived feature branch and, from this afternoon, pull request, is what lets you direct it and judge the result.
-->

---
layout: statement
title: Questions - Git
---

# Questions?

<p class="mt-6 text-lg opacity-80">The Git part</p>

<!--
Pause here. Ask for questions on everything in the Git part: staging, commits, branches, merge, rebase, Azure Repos, pushing to a shared main and cleaning up branches. Pull requests come this afternoon. After this the day goes on with the next part. Wait a few seconds longer than feels comfortable. If nobody asks, ask one person what was least clear.
-->
