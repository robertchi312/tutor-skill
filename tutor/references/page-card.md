# Page card: how a page should look when the app can draw

The student approved this look (Dec 2026): one card per page holding the formulas and pictures, then the explanation and questions as normal text below it.

## What goes in the card
- **Formulas typeset** (real matrices, fractions, subscripts), not code-block text.
- **Side-by-side columns** when the page compares two things. Each column: a short label, the formula, one line saying what it does.
- **One small picture per idea**, placed where the idea is explained. For example, "low spatial frequency" is a strip of slowly changing gray with its brightness curve underneath.
- Short labels and one-line captions only. No paragraphs inside the card.
- Static. No sliders or buttons unless the student asks.

## What goes below the card, as normal text
The page heading, the short explanation, and the questions. Make the card first, then write this text after it, so the student sees all of it.

## If the app can't draw
Use typeset math if the chat renders it (`$...$`), otherwise a code block, and point to the figure on the page.

## Template (HTML for an inline widget; KaTeX from cdnjs)
Adapt the content; keep the structure.

```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/KaTeX/0.16.9/katex.min.css">
<style>
.g2{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:24px}
.h{font-weight:500;font-size:15px;margin:0 0 10px}
.m{font-size:17px;min-height:84px;display:flex;align-items:center;justify-content:center}
.c{font-size:14px;color:var(--text-secondary);margin:8px 0 0;line-height:1.5}
.box{border:0.5px solid var(--border);border-radius:12px;padding:14px 16px;margin-top:14px}
.strip{display:flex;height:56px;border-radius:4px;overflow:hidden}
.strip div{flex:1}
</style>
<div class="g2">
  <div><p class="h">Smoothing (lowpass)</p><div class="m" id="mLP">plain-text fallback</div><p class="c">One line on what it does.</p></div>
  <div><p class="h">Edge detection (highpass)</p><div class="m" id="mHP">plain-text fallback</div><p class="c">One line on what it does.</p></div>
</div>
<div class="box">
  <p class="h">Low spatial frequency</p>
  <div class="strip" id="sLow"></div>
  <svg id="cLow" width="100%" viewBox="0 0 640 90" preserveAspectRatio="none" style="height:80px;display:block;margin-top:6px"></svg>
  <p class="c">Brightness changes gradually: smooth regions.</p>
</div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/KaTeX/0.16.9/katex.min.js"></script>
<script>
try{
katex.render("h=\\frac{1}{9}\\begin{bmatrix}1&1&1\\\\1&1&1\\\\1&1&1\\end{bmatrix}",document.getElementById('mLP'),{displayMode:true});
katex.render("h=\\begin{bmatrix}-1&-1&-1\\\\-1&8&-1\\\\-1&-1&-1\\end{bmatrix}",document.getElementById('mHP'),{displayMode:true});
}catch(e){}
function draw(stripId,svgId,cycles,cells){
  const s=document.getElementById(stripId);let h='';
  for(let i=0;i<cells;i++){const v=0.5-0.5*Math.cos(2*Math.PI*cycles*(i+0.5)/cells);const g=Math.round(25+v*205);h+='<div style="background:rgb('+g+','+g+','+g+')"></div>'}
  s.innerHTML=h;
  let p='';for(let x=0;x<=640;x+=2){const v=0.5-0.5*Math.cos(2*Math.PI*cycles*x/640);p+=(x?'L':'M')+x+' '+(80-v*68).toFixed(1)}
  document.getElementById(svgId).innerHTML='<line x1="0" x2="640" y1="84" y2="84" stroke="#888780"/><path d="'+p+'" fill="none" stroke="#378ADD" stroke-width="3"/>';
}
draw('sLow','cLow',1,48);
</script>
```
