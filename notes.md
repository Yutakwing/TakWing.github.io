---
layout: page
title: Notes
permalink: /notes/
---

<p class="notes-intro">A curated collection of academic notes on physiotherapy education, teaching and learning, assessment, artificial intelligence, virtual reality, simulation, clinical technology and related research.</p>

<div class="notes-toolbar" role="group" aria-label="Filter academic notes">
  <button type="button" class="notes-filter is-active" data-filter="all">All</button>
  <button type="button" class="notes-filter" data-filter="education">Education</button>
  <button type="button" class="notes-filter" data-filter="technology">Educational technology</button>
  <button type="button" class="notes-filter" data-filter="physiotherapy">Physiotherapy</button>
  <button type="button" class="notes-filter" data-filter="research">Research digests</button>
</div>

<h2>Graph view</h2>
<p class="graph-help">Drag nodes to explore relationships. Select a node to open the full note.</p>
<div id="notes-graph" aria-label="Interactive graph of academic notes"></div>

<h2>Academic notes</h2>
<div class="notes-grid">
  <article class="note-card" data-category="education"><p class="note-kicker">Assessment and simulation</p><h3><a href="{{ '/notes/objective-structured-clinical-examination/' | relative_url }}">Objective Structured Clinical Examination</a></h3><p>Design principles, station development, rubrics, simulated patients and quality assurance for OSCEs.</p></article>
  <article class="note-card" data-category="education"><p class="note-kicker">Curriculum</p><h3><a href="{{ '/notes/bphy104-functional-anatomy/' | relative_url }}">BPHY104 Functional Anatomy Course Development</a></h3><p>Course decisions, practical assessment arrangements and priorities for functional clinical application.</p></article>
  <article class="note-card" data-category="education"><p class="note-kicker">Curriculum</p><h3><a href="{{ '/notes/bphy106-movement-science/' | relative_url }}">BPHY106 Movement Science Development</a></h3><p>Teaching shoulder biomechanics, arthrokinematics and clinical application.</p></article>
  <article class="note-card" data-category="education"><p class="note-kicker">Teaching and learning</p><h3><a href="{{ '/notes/amee-2023/' | relative_url }}">AMEE 2023 Medical Education Conference Notes</a></h3><p>Assessment, student wellbeing, experiential learning, feedback and educational technology.</p></article>
  <article class="note-card" data-category="education"><p class="note-kicker">Teaching and learning</p><h3><a href="{{ '/notes/student-engagement/' | relative_url }}">Student Engagement in Health Professions Education</a></h3><p>Lesson structure, lecturer presence, interactive learning and barriers to engagement.</p></article>
  <article class="note-card" data-category="education technology"><p class="note-kicker">Teaching and learning</p><h3><a href="{{ '/notes/teaching-with-technology/' | relative_url }}">Teaching and Learning with Technology</a></h3><p>A practical framework for selecting, piloting and evaluating educational technology.</p></article>
  <article class="note-card" data-category="technology"><p class="note-kicker">Artificial intelligence</p><h3><a href="{{ '/notes/ai-foundations/' | relative_url }}">Artificial Intelligence: Foundations and Educational Use</a></h3><p>Core AI concepts, educational benefits, risks, transparency, privacy and governance.</p></article>
  <article class="note-card" data-category="technology"><p class="note-kicker">Artificial intelligence</p><h3><a href="{{ '/notes/generative-ai-teaching-learning/' | relative_url }}">Generative AI in Teaching and Learning</a></h3><p>Cognitive offloading, human agency, metacognitive ownership and assessment guidance.</p></article>
  <article class="note-card" data-category="technology"><p class="note-kicker">Research integrity</p><h3><a href="{{ '/notes/research-integrity-generative-ai/' | relative_url }}">Research Integrity in the Generative AI Era</a></h3><p>AI as a preliminary peer reviewer and the boundaries of responsible research collaboration.</p></article>
  <article class="note-card" data-category="technology"><p class="note-kicker">AI ethics</p><h3><a href="{{ '/notes/ai-rights/' | relative_url }}">AI Rights</a></h3><p>Ethical frameworks and questions concerning possible future rights for AI systems.</p></article>
  <article class="note-card" data-category="technology education"><p class="note-kicker">Virtual reality</p><h3><a href="{{ '/notes/vr-education-design-toolkit/' | relative_url }}">Virtual Reality Education Design Toolkit</a></h3><p>Twelve implementation elements covering alignment, readiness, safety, equity and evaluation.</p></article>
  <article class="note-card" data-category="physiotherapy"><p class="note-kicker">Clinical technology</p><h3><a href="{{ '/notes/trexo-paediatric-exoskeleton/' | relative_url }}">Trexo Paediatric Exoskeleton: Screening Notes</a></h3><p>Measurements, contraindications, precautions and pre-use screening considerations.</p></article>
  <article class="note-card" data-category="physiotherapy"><p class="note-kicker">Sport and research</p><h3><a href="{{ '/notes/para-sport-reaction-testing/' | relative_url }}">Para-sport Reaction and Cognitive Testing</a></h3><p>Reaction-test categories, flanker tasks and possible cognitive measures for athletes.</p></article>
  <article class="note-card" data-category="research technology physiotherapy"><p class="note-kicker">Weekly research digest</p><h3><a href="{{ '/notes/ai-physiotherapy-education-digest/' | relative_url }}">AI in Physiotherapy Education</a></h3><p>Current evidence, teaching applications and research questions for AI-supported physiotherapy education.</p></article>
</div>

<style>
.notes-intro{font-size:1.08rem;max-width:52rem}.notes-toolbar{display:flex;flex-wrap:wrap;gap:.55rem;margin:1.5rem 0 2rem}.notes-filter{border:1px solid #b8c7ce;background:#fff;color:#24434d;border-radius:999px;padding:.45rem .85rem;cursor:pointer}.notes-filter:hover,.notes-filter.is-active{background:#16697a;color:#fff;border-color:#16697a}.notes-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(235px,1fr));gap:1rem}.note-card{border:1px solid #d8e1e5;border-radius:12px;padding:1rem 1.1rem;background:#fff;box-shadow:0 2px 10px rgba(25,55,65,.05)}.note-card h3{font-size:1.08rem;margin:.2rem 0 .55rem}.note-card p:last-child{font-size:.93rem;margin-bottom:0}.note-kicker{text-transform:uppercase;letter-spacing:.06em;font-size:.72rem;color:#55757e;margin:0}.graph-help{font-size:.9rem;color:#5f6f75}.note-card.is-hidden{display:none}#notes-graph{width:100%;height:560px;border:1px solid #d8e1e5;border-radius:14px;background:linear-gradient(145deg,#f9fcfd,#eef5f6);overflow:hidden;margin-bottom:2rem}#notes-graph svg{display:block;width:100%;height:100%}.graph-link{stroke:#b8cbd0;stroke-width:1.4}.graph-node circle{stroke:#fff;stroke-width:2;filter:drop-shadow(0 2px 3px rgba(20,50,60,.2));cursor:grab}.graph-node text{font-size:11px;fill:#243d45;pointer-events:none;text-anchor:middle}.graph-node:focus circle,.graph-node:hover circle{stroke:#173f4a;stroke-width:3}@media(max-width:600px){#notes-graph{height:440px}.graph-node text{font-size:9px}}
</style>

<script>
(function(){
  const base='{{ site.baseurl }}';
  const nodes=[
    {id:'osce',label:'OSCE',group:'education',url:base+'/notes/objective-structured-clinical-examination/'},
    {id:'bphy104',label:'Functional Anatomy',group:'education',url:base+'/notes/bphy104-functional-anatomy/'},
    {id:'bphy106',label:'Movement Science',group:'education',url:base+'/notes/bphy106-movement-science/'},
    {id:'amee',label:'AMEE 2023',group:'education',url:base+'/notes/amee-2023/'},
    {id:'engagement',label:'Student Engagement',group:'education',url:base+'/notes/student-engagement/'},
    {id:'edtech',label:'Teaching with Technology',group:'education',url:base+'/notes/teaching-with-technology/'},
    {id:'ai',label:'AI Foundations',group:'technology',url:base+'/notes/ai-foundations/'},
    {id:'genai',label:'Generative AI',group:'technology',url:base+'/notes/generative-ai-teaching-learning/'},
    {id:'integrity',label:'Research Integrity',group:'technology',url:base+'/notes/research-integrity-generative-ai/'},
    {id:'rights',label:'AI Rights',group:'technology',url:base+'/notes/ai-rights/'},
    {id:'vr',label:'VR Design',group:'technology',url:base+'/notes/vr-education-design-toolkit/'},
    {id:'trexo',label:'Trexo',group:'physiotherapy',url:base+'/notes/trexo-paediatric-exoskeleton/'},
    {id:'parasport',label:'Para-sport Testing',group:'physiotherapy',url:base+'/notes/para-sport-reaction-testing/'},
    {id:'digest',label:'AI + Physiotherapy',group:'research',url:base+'/notes/ai-physiotherapy-education-digest/'}
  ];
  const edgePairs=[['osce','amee'],['osce','engagement'],['osce','edtech'],['bphy104','bphy106'],['amee','engagement'],['amee','ai'],['engagement','edtech'],['edtech','genai'],['edtech','vr'],['ai','genai'],['ai','integrity'],['ai','digest'],['genai','integrity'],['genai','digest'],['digest','osce'],['digest','engagement'],['trexo','bphy104'],['parasport','bphy106']];
  const colors={education:'#e07a5f',technology:'#168aad',physiotherapy:'#52b788',research:'#7b61a8'};
  const box=document.getElementById('notes-graph'); if(!box) return;
  const ns='http://www.w3.org/2000/svg',svg=document.createElementNS(ns,'svg'); box.appendChild(svg);
  const width=box.clientWidth||800,height=box.clientHeight||560;
  nodes.forEach((n,i)=>{const a=(Math.PI*2*i)/nodes.length;n.x=width/2+Math.cos(a)*width*.32;n.y=height/2+Math.sin(a)*height*.32;n.vx=0;n.vy=0});
  const byId=Object.fromEntries(nodes.map(n=>[n.id,n]));
  const edges=edgePairs.map(([a,b])=>({a:byId[a],b:byId[b],el:null}));
  edges.forEach(e=>{e.el=document.createElementNS(ns,'line');e.el.setAttribute('class','graph-link');svg.appendChild(e.el)});
  nodes.forEach(n=>{const g=document.createElementNS(ns,'g');g.setAttribute('class','graph-node');g.setAttribute('tabindex','0');g.setAttribute('role','link');g.setAttribute('aria-label','Open '+n.label);const c=document.createElementNS(ns,'circle');c.setAttribute('r','13');c.setAttribute('fill',colors[n.group]);const t=document.createElementNS(ns,'text');t.setAttribute('y','29');t.textContent=n.label;g.append(c,t);svg.appendChild(g);n.el=g;g.addEventListener('click',()=>location.href=n.url);g.addEventListener('keydown',e=>{if(e.key==='Enter'||e.key===' '){e.preventDefault();location.href=n.url}});let drag=false,ox=0,oy=0;g.addEventListener('pointerdown',e=>{drag=true;g.setPointerCapture(e.pointerId);ox=e.clientX-n.x;oy=e.clientY-n.y});g.addEventListener('pointermove',e=>{if(drag){n.x=e.clientX-ox;n.y=e.clientY-oy;n.vx=n.vy=0;draw()}});g.addEventListener('pointerup',()=>drag=false)});
  function draw(){edges.forEach(e=>{e.el.setAttribute('x1',e.a.x);e.el.setAttribute('y1',e.a.y);e.el.setAttribute('x2',e.b.x);e.el.setAttribute('y2',e.b.y)});nodes.forEach(n=>n.el.setAttribute('transform','translate('+n.x+' '+n.y+')'))}
  let ticks=0;function step(){nodes.forEach((a,i)=>{for(let j=i+1;j<nodes.length;j++){const b=nodes[j],dx=a.x-b.x,dy=a.y-b.y,d2=Math.max(dx*dx+dy*dy,100),f=5200/d2;a.vx+=dx*f*.001;a.vy+=dy*f*.001;b.vx-=dx*f*.001;b.vy-=dy*f*.001}});edges.forEach(e=>{const dx=e.b.x-e.a.x,dy=e.b.y-e.a.y,d=Math.max(Math.sqrt(dx*dx+dy*dy),1),f=(d-115)*.0007;e.a.vx+=dx*f;e.a.vy+=dy*f;e.b.vx-=dx*f;e.b.vy-=dy*f});nodes.forEach(n=>{n.vx+=(width/2-n.x)*.0005;n.vy+=(height/2-n.y)*.0005;n.vx*=.88;n.vy*=.88;n.x=Math.max(60,Math.min(width-60,n.x+n.vx));n.y=Math.max(35,Math.min(height-45,n.y+n.vy))});draw();if(ticks++<500)requestAnimationFrame(step)}draw();step();
  document.querySelectorAll('.notes-filter').forEach(btn=>btn.addEventListener('click',()=>{document.querySelectorAll('.notes-filter').forEach(b=>b.classList.remove('is-active'));btn.classList.add('is-active');const f=btn.dataset.filter;document.querySelectorAll('.note-card').forEach(card=>card.classList.toggle('is-hidden',f!=='all'&&!card.dataset.category.split(' ').includes(f))) }));
})();
</script>
