<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<script>
(function(){function show(t){var d=document.getElementById('boot-err');if(!d){d=document.createElement('div');d.id='boot-err';d.style.cssText='position:fixed;left:0;right:0;top:0;z-index:99999;background:#FEF2F2;color:#991B1B;padding:12px 16px;font:14px/1.6 -apple-system,sans-serif;border-bottom:2px solid #DC2626;white-space:pre-wrap;word-break:break-word';(document.body||document.documentElement).appendChild(d)}d.textContent='⚠ 易讀發生錯誤（不再白屏，請把下面這段文字貼給我）：\n'+t+'\n\n可嘗試：重新整理、清除瀏覽器快取；確認網路沒有擋 cdnjs.cloudflare.com / cdn.jsdelivr.net / cdn.tailwindcss.com；Netlify 請關閉 Asset optimization（Bundle/Minify JS）。'}
window.__showErr=show;
window.addEventListener('error',function(e){var t=e.target;if(t&&t!==window&&(t.src||t.href)){show('無法載入外部資源：'+(t.src||t.href));return}show((e.message||'未知錯誤')+(e.lineno?'\n(第 '+e.lineno+' 行，第 '+e.colno+' 欄)':''));},true);
window.addEventListener('unhandledrejection',function(e){var r=e.reason;show('未處理的非同步錯誤：'+((r&&(r.message||r.code))||String(r)))});
setTimeout(function(){if(document.getElementById('boot'))show('頁面 8 秒內沒有載入完成。多半是程式庫沒載入：React='+typeof React+'，ReactDOM='+typeof ReactDOM+'，htm='+typeof htm)},8000)})();
</script>
<title>易讀 EasyRead｜雙語簡報對照與考前重點</title>
<script src="https://cdn.tailwindcss.com/3.4.17"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/react/18.3.1/umd/react.production.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/react-dom/18.3.1/umd/react-dom.production.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/htm@3.1.1/dist/htm.umd.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2/dist/umd/supabase.min.js"></script>
<style>
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html,body,#root{height:100%}body{margin:0;background:#F6F3EC;font-family:"Noto Sans TC","PingFang TC","Microsoft JhengHei",system-ui,sans-serif;color:#1F2A37}
.hl{background:#FFF1A8;box-shadow:0 0 0 3px #FFF1A8;border-radius:4px}
</style>
</head>
<body>
<div id="root"><div id="boot" style="padding:24px;font:15px/1.8 -apple-system,sans-serif;color:#1F3A5F">📖 易讀載入中…<br><small style="color:#6B7280">若超過 8 秒仍沒有畫面，這裡會自動顯示原因。</small></div></div>
<script>
const {useState,useRef,useEffect}=React;
const html=htm.bind(React.createElement);
const NAVY='#1F3A5F',SAGE='#7C9A8A';

const WORKER_URL='https://odd-leaf-9415.lorawu0323.workers.dev';
const CFG={
  mode:'worker',
  key:'',
  model:'gemini-2.5-flash',
  supabaseUrl:'https://nsvsbptqntsttmubnknh.supabase.co',
  supabaseAnonKey:'sb_publishable_MHXByKzoW5KAz5Yi3vLLVQ_RrdNGPGs'
};
const ADMIN_EMAILS=['lorawu0323@gmail.com'];
const isAdminEmail=em=>Boolean(em&&ADMIN_EMAILS.includes(String(em).trim().toLowerCase()));

const sb=(window.supabase&&CFG.supabaseUrl&&CFG.supabaseAnonKey)
  ?window.supabase.createClient(CFG.supabaseUrl,CFG.supabaseAnonKey,{auth:{persistSession:true,autoRefreshToken:true}})
  :null;

const AUTH={
  session:null,
  user:null,
  usage:null,
  plans:[],
  canFolders:false,
  listeners:new Set(),
  notify(){this.listeners.forEach(fn=>{try{fn(this.snapshot())}catch(_){}})},
  snapshot(){return{session:this.session,user:this.user,usage:this.usage,plans:this.plans,canFolders:this.canFolders}},
  subscribe(fn){this.listeners.add(fn);return()=>this.listeners.delete(fn)},
  async token(){
    if(!sb)return '';
    const {data}=await sb.auth.getSession();
    this.session=data&&data.session||null;
    this.user=this.session&&this.session.user||null;
    return this.session&&this.session.access_token||'';
  },
  async refreshUsage(){
    if(!sb||!this.user){this.usage=null;this.canFolders=false;this.notify();return null}
    try{
      const tok=await this.token();
      if(!tok)return null;
      const r=await fetch(WORKER_URL.replace(/\/$/,'')+'/usage',{headers:{Authorization:'Bearer '+tok}});
      if(r.ok){
        this.usage=await r.json();
        const {data:cf}=await sb.rpc('can_use_folders');
        this.canFolders=Boolean(cf);
        this.notify();
        return this.usage;
      }
    }catch(_){}
    return this.usage;
  },
  async loadPlans(){
    if(!sb)return [];
    try{
      const {data}=await sb.from('plans').select('*').order('price_early',{ascending:true});
      if(Array.isArray(data)&&data.length){this.plans=data;this.notify()}
      return this.plans;
    }catch(_){return this.plans}
  },
  async init(){
    if(!sb)return;
    await this.loadPlans();
    const {data}=await sb.auth.getSession();
    this.session=data&&data.session||null;
    this.user=this.session&&this.session.user||null;
    if(this.user)await this.refreshUsage();
    this.notify();
    sb.auth.onAuthStateChange(async(_ev,sess)=>{
      this.session=sess||null;
      this.user=sess&&sess.user||null;
      if(this.user)await this.refreshUsage();
      else{this.usage=null;this.canFolders=false}
      this.notify();
    });
  }
};

let SLIDES=[
{t:['Supply and Demand','供給與需求'],b:[['Demand falls as price rises (law of demand).','價格上升時，需求量會下降（需求法則）。'],['Supply rises as price rises (law of supply).','價格上升時，供給量會增加（供給法則）。'],['Equilibrium is where the two curves meet.','兩條曲線的交會點就是均衡。']],
 terms:[['Equilibrium','均衡','供給量等於需求量時的價格與數量。'],['Law of Demand','需求法則','其他條件不變，價格越高，買得越少。']],
 pts:['價格是供需雙方溝通的訊號。','均衡 = 市場沒有短缺也沒有過剩。','考試常考：曲線「移動」與「沿著曲線移動」的差別。'],
 q:{q:'當價格高於均衡價格時，市場會出現什麼情況？',o:['短缺','過剩','剛好均衡'],a:1,e:'價格過高 → 供給量 > 需求量 → 過剩，價格會往下調整。'}},
{t:['Elasticity','彈性'],b:[['Elasticity measures sensitivity to price changes.','彈性衡量數量對價格變動的敏感程度。'],['Elastic goods: luxuries with many substitutes.','有彈性的商品：替代品多的奢侈品。'],['Inelastic goods: necessities such as medicine.','缺乏彈性的商品：如藥品等必需品。']],
 terms:[['Price Elasticity','價格彈性','需求量變動百分比 ÷ 價格變動百分比。'],['Substitute','替代品','可以互相取代的商品，替代品越多彈性越大。']],
 pts:['彈性 > 1：價格一漲，買的人明顯變少。','必需品通常缺乏彈性。','廠商定價策略的核心概念。'],
 q:{q:'下列何者最可能「缺乏彈性」？',o:['名牌手錶','胰島素','巧克力口味冰淇淋'],a:1,e:'必需品且無替代品，價格上漲時需求量幾乎不變。'}},
{t:['Market Failure','市場失靈'],b:[['Externalities are costs borne by third parties.','外部性是由第三方承擔的成本或利益。'],['Public goods are non-excludable and non-rival.','公共財具有非排他性與非競爭性。'],['Governments may intervene with taxes or subsidies.','政府可透過課稅或補貼介入。']],
 terms:[['Externality','外部性','交易對無關第三方造成的影響。'],['Public Good','公共財','人人可用且不會因使用而減少，如路燈。']],
 pts:['市場自己搞不定時，才需要政府。','污染 = 負外部性；教育 = 正外部性。','申論題常要求舉例並說明政策工具。'],
 q:{q:'工廠排放廢氣影響附近居民，屬於哪一種情形？',o:['正外部性','負外部性','公共財'],a:1,e:'第三方承擔了未被計入價格的成本，即負外部性。'}}];
let DOC_SUMMARY={done:false,overview:'',points:[],sections:[],quiz:null};
let DOC_EXAM_CACHE={mini:[],full:[]};
const PB=['bg-[#E8EFEA] text-[#1F3A5F] border border-[#CFDCD3]','bg-amber-100 text-amber-800 border border-amber-300','bg-[#1F3A5F] text-white'];
const PDFJS='https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/';
const loadPdf=()=>window.pdfjsLib?Promise.resolve(window.pdfjsLib):new Promise((ok,no)=>{const s=document.createElement('script');s.src=PDFJS+'pdf.min.js';s.onload=()=>window.pdfjsLib?ok(window.pdfjsLib):no();s.onerror=()=>no();document.head.appendChild(s)});
const renderCells=async(pg,grid)=>{
 const v0=pg.getViewport({scale:1}),g=grid==='auto'?(v0.width<v0.height?[2,3]:[2,2]):grid,vp=pg.getViewport({scale:g?Math.min(3.2,1.3*Math.max(...g)):1.3}),cv=document.createElement('canvas');cv.width=vp.width;cv.height=vp.height;
 const cx=cv.getContext('2d',{willReadFrequently:true});cx.fillStyle='#fff';cx.fillRect(0,0,cv.width,cv.height);
 await pg.render({canvasContext:cx,viewport:vp}).promise;
 if(!g)return [{img:cv.toDataURL('image/jpeg',0.8),ar:cv.width/cv.height}];
 const [gc,gr]=g,cw=Math.floor(cv.width/gc),ch=Math.floor(cv.height/gr),res=[];
 for(let r=0;r<gr;r++)for(let c=0;c<gc;c++){
  const d=cx.getImageData(c*cw,r*ch,cw,ch).data;let ink=0;for(let i=0;i<d.length;i+=16)if(d[i]<235||d[i+1]<235||d[i+2]<235)ink++;
  if(ink/(d.length/16)<0.01)continue;
  const o=document.createElement('canvas');o.width=cw;o.height=ch;o.getContext('2d').drawImage(cv,c*cw,r*ch,cw,ch,0,0,cw,ch);
  res.push({img:o.toDataURL('image/jpeg',0.85),ar:cw/ch})}
 return res};
const pushCells=(out,cells,p,total,base,fullText)=>{
 if(cells===null){out.push(base);return}
 cells.forEach((c,k)=>{const n=out.length+1,useTxt=cells.length===1&&fullText&&fullText.length>=25;out.push(Object.assign({},base,{img:c.img,ar:c.ar,paste:useTxt?fullText:'',t:cells.length>1?['Slide '+n,'第 '+n+' 張']:base.t,sum:''}))})};
const LIM=[[25,15],[80,30],[200,80]];
const loadZip=()=>window.JSZip?Promise.resolve(window.JSZip):new Promise((ok,no)=>{const s=document.createElement('script');s.src='https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js';s.onload=()=>window.JSZip?ok(window.JSZip):no();s.onerror=()=>no();document.head.appendChild(s)});
const enrich=s=>{s.zb=[];s.sum='';s.st='';s.err='';s.pts=['AI 正在整理本頁重點…'];s.terms=[];s.q={q:'模擬考題產生中…',o:['—','—'],a:0,e:''}};
const resetDocSummary=()=>{DOC_SUMMARY={done:false,overview:'',points:[],sections:[],quiz:null};DOC_EXAM_CACHE={mini:[],full:[]};return DOC_SUMMARY};
const textSlide=(n,ss)=>mk('Slide '+n,'第 '+n+' 張',ss.length?ss.map(s=>[s,'']):[['(No text on this slide.)','']],null,ss.length?'單元摘要：'+ss[0].slice(0,70)+(ss[0].length>70?'…':''):'這一張沒有文字內容。');
const imgFiles=new Map();
const d2b=u=>{const [h,b]=u.split(','),m=/:(.*?);/.exec(h)[1],a=atob(b),n=new Uint8Array(a.length);for(let k=0;k<a.length;k++)n[k]=a.charCodeAt(k);return new Blob([n],{type:m})};

const RETRY_STATUS=new Set([429,500,502,503,504]);
const sleep=ms=>new Promise(r=>setTimeout(r,ms));
const TSYS='你是大學講義專業翻譯員。將投影片內容完整、精準翻成繁體中文（台灣用語），不省略也不過度摘要。規則：1.保留原有條列結構；2.專有名詞首次出現寫「中文（English）」，之後寫中文；3.數字、單位、公式與符號（如 H₂O、Na⁺、10⁻³）用 Unicode 原樣保留，不用 LaTeX；4.若是圖片，完整辨識圖中標題、內文與圖表文字後翻譯，看不清寫「（無法辨識）」；5.略過頁碼與版權雜訊。只輸出純 JSON，不要 markdown 標記：{"slides":[{"n":1,"title":"中文標題","bullets":["譯文1","譯文2"]}]}';
const STUDY='根據以下投影片譯文，用繁體中文產生學習輔助。化學式、科學記號與數字（如 H₂O、Na⁺、10⁻³、1.5×10⁶）請用 Unicode 字元原樣輸出，不要使用 LaTeX 或反斜線，字串中的換行請寫成 \\n。只回傳 JSON：{"points":["3 條白話文重點"],"terms":[{"en":"","zh":"","def":"簡短定義"}],"quiz":{"q":"","options":["","",""],"answer":0,"explain":""}}。專有名詞最多 4 個，必須出自譯文。';
const DOC_STUDY='你是大學考前重點整理助教。根據整份講義各頁內容，用繁體中文（台灣用語）統整「整份講義」的核心主旨、全篇必考重點、章節脈絡與 1 題跨章節綜合測驗。只回傳純 JSON，不要 markdown 標記：{"overview":"一句到兩句說明整份講義的核心主旨","points":["整份最重要的白話文重點（約 4～6 點）"],"sections":[{"title":"章節或主題名稱","summary":"這部分講什麼與考前提醒"}],"quiz":{"q":"跨章節綜合測驗題目","options":["選項A","選項B","選項C"],"answer":0,"explain":"解析說明"}}。';
const buildExamPrompt=(corpus,count,label)=>
  `你是大學出題助教。請依據以下整份講義內容，用繁體中文（台灣用語）出「${label}」共 ${count} 題單選測驗題（每題 4 個選項 A/B/C/D，附正確答案索引 0~3 與簡短解析）。只回傳純 JSON，不要 markdown 標記：{"questions":[{"q":"題目","options":["選項A","選項B","選項C","選項D"],"answer":0,"explain":"解析"}]}\n\n講義內容：\n${corpus}`;

const b2d=b=>new Promise((ok,no)=>{const f=new FileReader();f.onload=()=>ok(f.result);f.onerror=no;f.readAsDataURL(b)});
const shrink=async b=>{try{const bm=await createImageBitmap(b),k=Math.min(1,1024/Math.max(bm.width,bm.height)),c=document.createElement('canvas');c.width=Math.round(bm.width*k);c.height=Math.round(bm.height*k);const cx=c.getContext('2d');cx.fillStyle='#fff';cx.fillRect(0,0,c.width,c.height);cx.drawImage(bm,0,0,c.width,c.height);return c.toDataURL('image/jpeg',0.72)}catch(e){return b2d(b)}};
const withRetry=async(f,ms=2000,cb,cool,mx)=>{let tc=0;const maxTry=mx==null?2:mx;for(let t=0;;t++){try{return await f()}catch(e){const c=e&&e.code;if(c==='aborted')throw e;
 if((c==='rate_limited'||c==='overloaded')&&cool&&tc<cool.n){tc++;if(cb)cb(tc,true);await new Promise(r=>setTimeout(r,cool.ms*(c==='overloaded'?1.2:1)));if(cool.alive&&!cool.alive())throw{code:'aborted'};t--;continue}
 if(!['not_granted','no_ai','no_img','declined','bad_key','model_404','no_backend','login_required','invalid_token','email_not_confirmed','quota_exceeded','points_exceeded','file_too_large'].includes(c)&&t<maxTry){if(cb)cb(t+1);await new Promise(r=>setTimeout(r,ms*(t+1)));continue}
 throw e}}};
const errMsg=e=>{try{console.warn('[EasyRead AI]',e)}catch(_){}
 const c=e&&e.code;
 if(c==='login_required'||c==='invalid_token')return '請先登入帳號後再使用翻譯與 AI 功能。';
 if(c==='email_not_confirmed')return '請先到信箱點擊驗證連結，完成 Email 驗證後再使用。';
 if(c==='quota_exceeded'||c==='points_exceeded'||c==='file_too_large')return (e&&e.message)||'目前方案額度或點數不足，請至方案與定價查看。';
 if(c==='overloaded')return '目前翻譯尖峰，系統正在自動排隊或重試，請稍候再試。';
 if(c==='rate_limited')return '目前請求較頻繁，系統已放慢節奏排隊中，稍候幾秒再試即可。';
 if(c==='net_blocked'||e instanceof TypeError)return '目前網路連線不穩，請確認網路後再試一次。';
 if(c==='no_backend'||e.status===404||c==='model_404'||c==='bad_key')return (e&&e.message)||('翻譯服務異常（代碼：'+(e&&e.status||c)+'），請稍後再試一次。');
 return '這一頁暫時沒有順利取得譯文，請稍候再試一次。';};
const hasAI=()=>typeof window!=='undefined'&&window.claude&&window.claude.use;
const ENGOPT={auto:true,conc:2,batch:1,gap:600,coolWait:2500,coolRetries:2,breaker:0,coolMs:3000,retries:2,imgBatch:1,retryMs:1200};
const bufNotify=sv=>{let t=0;return()=>{if(t)return;t=setTimeout(()=>{t=0;sv(v=>v+1)},120)}};
const fixEsc=x=>{let o='',ins=false;
 for(let i=0;i<x.length;i++){const c=x[i];
  if(!ins){if(c==='"'){ins=true;o+=c}else if(c===','){let j=i+1;while(j<x.length&&/\s/.test(x[j]))j++;if(x[j]!=='}'&&x[j]!==']')o+=c}else o+=c;continue}
  if(c==='\\'){const w=/^[A-Za-z]+/.exec(x.slice(i+1,i+40)),n=x[i+1];
   if(n!==undefined&&'"\\/'.indexOf(n)>=0){o+=c+n;i++}
   else if(n==='u'&&/^[0-9a-fA-F]{4}$/.test(x.substr(i+2,4))){o+=x.substr(i,6);i+=5}
   else if(n!==undefined&&'bfnrt'.indexOf(n)>=0&&!(w&&w[0].length>=2)){o+=c+n;i++}
   else o+='\\\\';
   continue}
  if(c==='"'){let j=i+1;while(j<x.length&&/\s/.test(x[j]))j++;const nx=x[j];if(nx===undefined||nx===','||nx==='}'||nx===']'||nx===':'){ins=false;o+=c}else o+='\\"';continue}
  const k=c.charCodeAt(0);if(k<32)o+=c==='\n'?'\\n':c==='\t'?'\\t':c==='\r'?'\\r':'\\u'+('000'+k.toString(16)).slice(-4);else o+=c}
 return o};
const closeJson=x=>{const st=[];let ins=false,esc=false;
 for(const c of x){if(ins){if(esc)esc=false;else if(c==='\\')esc=true;else if(c==='"')ins=false;continue}if(c==='"')ins=true;else if(c==='{'||c==='[')st.push(c);else if(c==='}'||c===']')st.pop()}
 const cl=st.reverse().map(c=>c==='{'?'}':']').join('');let y=x+(ins?'"':'');
 return [y.replace(/,\s*$/,'')+cl,y.replace(/,?\s*"[^"]*"\s*:?\s*$/,'').replace(/,\s*$/,'')+cl]};
const parseLoose=t=>{let s=String(t==null?'':t).trim().replace(/^```[a-zA-Z]*\s*/,'').replace(/\s*```$/,'');
 const a=s.search(/[\[{]/);if(a<0)return{__raw:s};
 const st=s.slice(a),b=Math.max(st.lastIndexOf('}'),st.lastIndexOf(']')),cs=[b>0?st.slice(0,b+1):st,st];
 for(const c0 of cs){try{return JSON.parse(c0)}catch(e){}
  const f=fixEsc(c0);try{return JSON.parse(f)}catch(e){}
  for(const y of closeJson(f)){try{return JSON.parse(y)}catch(e){}}}
 return{__raw:s}};
const toStrs=v=>Array.isArray(v)?v.map(x=>typeof x==='string'?x:(x&&typeof x==='object'?Object.values(x).filter(y=>typeof y==='string').join(' '):String(x))).map(x=>x.trim()).filter(Boolean):(typeof v==='string'?v.split(/\n+/).map(x=>x.trim()).filter(Boolean):[]);
const toSlides=(out,items)=>{const m={};
 let a=Array.isArray(out)?out:(out&&(out.slides||out.translations||out.pages))||(out&&out.bullets?[out]:[]);
 if(!Array.isArray(a))a=[];
 a.forEach((o,k)=>{if(o&&typeof o==='object'){const n=+(o.n||o.index||k+1);m[n]={title:String(o.title||''),bullets:toStrs(o.bullets||o.translation||o.zh||o.text)}}});
 return items.map((_,k)=>m[k+1]&&(m[k+1].bullets.length||m[k+1].title)?m[k+1]:undefined)};
const normStudy=o=>{if(o&&o.__raw){const L=String(o.__raw).replace(/[{}\[\]"]/g,' ').split(/\n+/).map(x=>x.replace(/^[\s\-*•\d.、)]+/,'').trim()).filter(x=>x.length>1);return{points:L.slice(0,3),terms:[],quiz:null}}
 o=o||{};return{points:toStrs(o.points),terms:(Array.isArray(o.terms)?o.terms:[]).filter(t=>t&&typeof t==='object'),quiz:o.quiz&&typeof o.quiz==='object'?o.quiz:null}};
const normDocSummary=o=>{
 o=o||{};
 const sections=(Array.isArray(o.sections)?o.sections:[]).map(sec=>{
  if(!sec||typeof sec!=='object')return null;
  const title=String(sec.title||sec.heading||'').trim();
  const summary=String(sec.summary||sec.desc||sec.text||'').trim();
  if(!title&&!summary)return null;
  return{title:title||'重點章節',summary};
 }).filter(Boolean);
 const q=o.quiz&&typeof o.quiz==='object'?o.quiz:null;
 const opts=q&&Array.isArray(q.options)?q.options.map(String).filter(Boolean):[];
 const quiz=(q&&q.q&&opts.length>1)?{q:String(q.q),o:opts,a:Math.min(opts.length-1,Math.max(0,Number(q.answer)||0)),e:String(q.explain||'')}:null;
 return{overview:String(o.overview||o.summary||'').trim(),points:toStrs(o.points||o.highlights),sections,quiz};
};
const normQuestions=(out,targetCount)=>{
 const rawList=Array.isArray(out)?out:(out&&(out.questions||out.quiz||out.items))||[];
 const list=(Array.isArray(rawList)?rawList:[]).map(item=>{
  if(!item||typeof item!=='object')return null;
  const q=String(item.q||item.question||item.prompt||'').trim();
  const opts=(Array.isArray(item.options)?item.options:(Array.isArray(item.o)?item.o:[])).map(x=>String(x||'').trim()).filter(Boolean);
  if(!q||opts.length<2)return null;
  const ansIdx=Number.isFinite(Number(item.answer))?Number(item.answer):(Number.isFinite(Number(item.a))?Number(item.a):0);
  return{q,o:opts.slice(0,4),a:Math.min(opts.length-1,Math.max(0,Math.floor(ansIdx))),e:String(item.explain||item.e||'').trim()};
 }).filter(Boolean);
 return list.slice(0,targetCount);
};

const CJK=/[㐀-鿿豈-﫿]/;
const isNoise=t=>/©|\(c\)\s*\d{4}|copyright\s*(?:©|\(c\)|\d{4})|all rights reserved|cengage|may not be (?:copied|scanned|duplicated|reproduced)|due to electronic rights|保留所有權利|版權所有/i.test(t)||/^\s*(?:page|p\.|頁|第)?\s*\d{1,4}\s*(?:\/\s*\d{1,4}|頁)?\s*$/i.test(t);
const stripEn=t=>{let x=String(t);
 const m=/(?:^|[\s\/|｜])([A-Za-z][A-Za-z0-9'’\-]*(?:\s+[A-Za-z0-9][A-Za-z0-9'’\-,.;:%]*){3,}[.!?]?)\s*$/.exec(x);
 if(m&&CJK.test(x.slice(0,m.index)))x=x.slice(0,m.index);
 x=x.replace(/^\s*[A-Za-z][A-Za-z0-9'’\-]*(?:\s+[A-Za-z0-9][A-Za-z0-9'’\-,.;:%]*){3,}[.!?]?\s*(?:[\/|｜]\s*)?(?=[㐀-鿿])/,'');
 return x.replace(/[\s\/|｜]+$/,'').trim()};
const cleanZh=list=>{const out=[];(Array.isArray(list)?list:[]).forEach(raw=>{String(raw==null?'':raw).split(/\n+/).forEach(l=>{
 let t=l.replace(/^[\s\-*•●]+/,'').trim();if(!t||isNoise(t))return;
 if(CJK.test(t))t=stripEn(t);else if((t.match(/[A-Za-z]{2,}/g)||[]).length>=3)return;
 if(t&&!isNoise(t))out.push(t)})});return out};
const cleanTitle=t=>{t=String(t||'').trim();if(!t||isNoise(t)||!CJK.test(t))return '';return stripEn(t)};
const cropHit=(r,px,py,W,H,T)=>{const L=r.x*W,Tp=r.y*H,R=(r.x+r.w)*W,B=(r.y+r.h)*H;let l=Math.abs(px-L)<=T,rr=Math.abs(px-R)<=T,t=Math.abs(py-Tp)<=T,b=Math.abs(py-B)<=T;
 if(l&&rr){if(Math.abs(px-L)<=Math.abs(px-R))rr=false;else l=false}if(t&&b){if(Math.abs(py-Tp)<=Math.abs(py-B))b=false;else t=false}
 if(!(px>L-T&&px<R+T&&py>Tp-T&&py<B+T))return null;return{l,r:rr,t,b,mv:!(l||rr||t||b)}};
const cropApply=(d,px,py)=>{const dx=(px-d.sx)/d.W,dy=(py-d.sy)/d.H,o=d.r0,mw=30/d.W,mh=30/d.H,cl=(v,a,b)=>Math.max(a,Math.min(b,v));let x=o.x,y=o.y,w=o.w,h=o.h;
 if(d.mv){x=cl(o.x+dx,0,1-o.w);y=cl(o.y+dy,0,1-o.h)}
 else{if(d.l){const nx=cl(o.x+dx,0,o.x+o.w-mw);w=o.x+o.w-nx;x=nx}if(d.r)w=cl(o.w+dx,mw,1-o.x);if(d.t){const ny=cl(o.y+dy,0,o.y+o.h-mh);h=o.y+o.h-ny;y=ny}if(d.b)h=cl(o.h+dy,mh,1-o.y)}
 return{x,y,w,h}};

const applyQuotaHeaders=(res)=>{
  if(!res||!res.headers)return;
  if(!AUTH.usage)AUTH.usage={plan:'free',plan_name:'免費體驗版',period:'lifetime',used:0,limit:15,remaining:15,extra_points:0};
  const rem=res.headers.get('x-quota-remaining');
  const lim=res.headers.get('x-quota-limit');
  const pln=res.headers.get('x-quota-plan');
  const rst=res.headers.get('x-quota-resets-at');
  const pts=res.headers.get('x-extra-points');
  let changed=false;
  if(rem!==null&&rem!==''&&!Number.isNaN(Number(rem))){AUTH.usage.remaining=Math.max(0,Number(rem));changed=true}
  if(lim!==null&&lim!==''&&!Number.isNaN(Number(lim))){AUTH.usage.limit=Number(lim);if(rem!==null)AUTH.usage.used=Math.max(0,Number(lim)-AUTH.usage.remaining);changed=true}
  if(pts!==null&&pts!==''&&!Number.isNaN(Number(pts))){AUTH.usage.extra_points=Math.max(0,Number(pts));changed=true}
  if(pln){AUTH.usage.plan=pln;changed=true}
  if(rst){AUTH.usage.resets_at=rst;changed=true}
  if(changed)AUTH.notify();
};

const extractWorkerJson=async r=>{
 applyQuotaHeaders(r);
 const raw=await r.text();
 let errObj=null;
 try{const tmp=JSON.parse(raw);if(tmp&&tmp.error)errObj=tmp.error}catch(_){}
 if(r.status===401)throw{code:(errObj&&errObj.code)||'invalid_token',status:401,message:(errObj&&errObj.message)||'請先登入後再使用。'};
 if(r.status===403)throw{code:(errObj&&errObj.code)||'email_not_confirmed',status:403,message:(errObj&&errObj.message)||'請先完成信箱驗證。'};
 if(r.status===402)throw{code:(errObj&&errObj.code)||'quota_exceeded',status:402,message:(errObj&&errObj.message)||'額度已用完，請升級方案。',detail:errObj};
 if(r.status===413)throw{code:(errObj&&errObj.code)||'file_too_large',status:413,message:(errObj&&errObj.message)||'超過單檔限制。',detail:errObj};
 if(r.status===429)throw{code:'rate_limited',status:429,message:raw};
 if(r.status===503)throw{code:'overloaded',status:503,message:raw};
 if(!r.ok)throw{code:r.status===404?'no_backend':'server',status:r.status,message:(errObj&&errObj.message)||raw};
 let j;try{j=JSON.parse(raw)}catch(_){return parseLoose(raw)}
 if(j&&Array.isArray(j.candidates)){
  const txt=(((j.candidates[0]||{}).content||{}).parts||[]).map(p=>p.text||'').join('');
  return parseLoose(txt);
 }
 return j;
};

const callWorker=async(mode,prompt,image='',extra={})=>{
 const tok=await AUTH.token();
 if(!tok)throw{code:'login_required',status:401,message:'請先登入帳號後再使用。'};
 let r;
 try{
  r=await fetch(WORKER_URL,{
   method:'POST',
   headers:{
     'Content-Type':'application/json',
     'Authorization':'Bearer '+tok
   },
   body:JSON.stringify(Object.assign({mode,prompt,image,model:CFG.model||'gemini-2.5-flash'},extra))
  });
 }catch(e){throw{code:'net_blocked',message:String(e&&e.message||'')}}
 return extractWorkerJson(r);
};

const translateBatch=async(items,extra={})=>{
 const imgs=[];
 const parts=items.map((it,k)=>{
  const h='【第 '+(k+1)+' 張】';
  if(it.text)return h+'\n'+it.text;
  imgs.push(it.blob);
  return h+'（圖片 '+imgs.length+'）';
 });
 const imgData=imgs.length?await shrink(imgs[0]):'';
 const fileMb=imgData?Math.round((imgData.length*0.75)/(1024*1024)*100)/100:0;
 const out=await callWorker('translate',TSYS+'\n\n'+parts.join('\n\n'),imgData,Object.assign({pages:items.length,file_mb:fileMb},extra));
 return toSlides(out,items);
};
const translateAll=async(items,extra={})=>{
 const res=await translateBatch(items,extra);
 if(items.length>1&&res.some(x=>!x)){
  for(let k=0;k<items.length;k++){
   if(!res[k]){
    try{res[k]=(await translateBatch([items[k]],extra))[0]}
    catch(e){if(e&&['rate_limited','overloaded','bad_key','model_404','no_backend','login_required','invalid_token','email_not_confirmed','quota_exceeded','file_too_large'].includes(e.code))break}
   }
  }
 }
 return res;
};
const studyJson=async text=>{
 const out=await callWorker('study',STUDY+'\n\n'+text,'');
 return normStudy(out);
};
const buildDeckCorpus=()=>{
 const chunks=[];
 SLIDES.forEach((s,i)=>{
  const head='【第 '+(i+1)+' 頁】'+(s.t?s.t[1]+' / '+s.t[0]:'');
  const zh=cleanZh(s.up?(s.zb||[]):(s.b||[]).map(x=>x[1]).filter(Boolean));
  const en=s.paste||(!s.img?(s.b||[]).map(x=>x[0]).filter(t=>t&&t[0]!=='(').join(' / '):'');
  const body=zh.length?('重點／譯文：'+zh.join('；')):(en?('原文：'+en):(s.sum||'（圖片頁）'));
  chunks.push(head+'\n'+body);
 });
 return chunks.join('\n\n').slice(0,22000);
};
const docSummaryJson=async()=>{
 const corpus=buildDeckCorpus();
 const out=await callWorker('study',DOC_STUDY+'\n\n'+corpus,'');
 return normDocSummary(out);
};
const docExamJson=async(count,label)=>{
 const corpus=buildDeckCorpus();
 const out=await callWorker('study',buildExamPrompt(corpus,count,label),'');
 return normQuestions(out,count);
};

function makeEngine(get,notify,o={}){
 const r={n:0,gen:0,stop:false,pri:[],cur:0},MAXN=o.conc||1,BS=o.batch||2;
 const blobOf=s=>s.img?(String(s.img).startsWith('data:')?d2b(s.img):imgFiles.get(s.img)):null;
 const textOf=s=>s.paste||(!s.img?(s.b||[]).map(x=>x[0]).filter(t=>t&&t[0]!=='(').join('\n'):'');
 const isImg=i=>{const s=get()[i];return !!(s&&s.img&&!s.paste)};
 const cap=l=>l.some(isImg)&&o.imgBatch?o.imgBatch:BS;
 const go=async(idx,auto)=>{const g=r.gen,S=get(),rows=[];
  idx.forEach(i=>{const s=S[i],it={text:textOf(s),blob:blobOf(s)};if(it.text||it.blob){s.st='busy';s.err='';s.cool=false;s.cd=false;s.rt=0;rows.push({s,it,img:s.img})}else{s.st='err';s.err='這一張沒有可翻譯的內容，請用「貼上本頁原文」。'}});
  if(!rows.length){notify();return}
  r.n++;notify();
  try{const res=await withRetry(()=>translateAll(rows.map(x=>x.it)),o.retryMs,(n,c)=>{if(g!==r.gen)throw{code:'aborted'};rows.forEach(x=>{x.s.rt=n;x.s.cd=!!c});notify()},o.coolRetries?{n:o.coolRetries,ms:o.coolWait||10000,alive:()=>g===r.gen}:null,o.retries);
   if(g!==r.gen)return;
   r.slow=false;r.cdn=0;rows.forEach((x,k)=>{const q=res[k],s=x.s;if(s.img!==x.img)return;if(q&&Array.isArray(q.bullets)&&(q.bullets.length||q.title)){s.zb=cleanZh(q.bullets.map(String));s.sum=s.zb.length?'':'（此頁沒有需要翻譯的內容：只有頁碼、版權宣告或圖片）';const tt=cleanTitle(q.title);if(tt)s.t=[s.t[0],tt];s.st='done'}else{s.st='err';s.err='這一張沒有取得譯文，請按重試。'}})
  }catch(e){if(g!==r.gen)return;const m=errMsg(e);rows.forEach(x=>{if(x.s.img!==x.img)return;x.s.st='err';x.s.err=m;x.s.cool=!!(e&&(e.code==='rate_limited'||e.code==='overloaded'))});if(e&&(e.code==='rate_limited'||e.code==='overloaded')){r.coolUntil=Date.now()+(o.coolMs||6000);r.slow=true;r.cdn=(r.cdn||0)+1;if(o.breaker&&r.cdn>=o.breaker){r.slow=true;r.cdn=1}}
   if(e&&(e.code==='bad_key'||e.code==='net_blocked'||e.code==='model_404'||e.code==='no_backend'||e.code==='login_required'||e.code==='invalid_token'||e.code==='email_not_confirmed'||e.code==='quota_exceeded'||e.code==='file_too_large')){r.stop=true;S.forEach(s=>{if(s.up&&s.st===''){s.st='err';s.err=m}});r.pri=[]}
   if(e&&(e.code==='quota_exceeded'||e.code==='points_exceeded')&&typeof o.onQuota==='function')o.onQuota(m)}
  finally{r.n--;if(auto&&o.gap)r.nextAt=Date.now()+(r.slow?o.gap*2.5:o.gap);notify();setTimeout(pump,0)}};
 const pump=()=>{while(!r.stop&&r.n<MAXN){let idx,man=0;
   if(r.pri.length){idx=r.pri.shift();man=1}
   else{if(!o.auto)break;const w=(r.nextAt||0)-Date.now();if(w>0){clearTimeout(r.tm);r.tm=setTimeout(pump,w+20);break}
    const p=[];get().forEach((s,i)=>{if(s.up&&s.st==='')p.push(i)});if(!p.length)break;
    p.sort((x,y)=>{const dx=x>=r.cur?x-r.cur:(r.cur-x)+1000,dy=y>=r.cur?y-r.cur:(r.cur-y)+1000;return dx-dy});
    idx=[p[0]];
    for(let k=1;k<p.length&&idx.length+1<=cap(idx.concat([p[k]]))&&p[k]===idx[idx.length-1]+1;k++)idx.push(p[k])}
   go(idx,!man)}};
 return {r,pump,go,
  run:i=>{const s=get()[i];if(!s||!s.up||s.st==='busy')return;
   s.st='';s.err='';s.cool=false;r.stop=false;r.coolUntil=0;r.pri.unshift([i]);notify();pump()},
  retryAll:()=>{r.coolUntil=0;const f=[];get().forEach((s,i)=>{if(s.up&&s.st==='err'){s.st='';s.err='';s.cool=false;f.push(i)}});for(let k=0;k<f.length;k+=BS)r.pri.push(f.slice(k,k+BS));r.stop=false;notify();pump()},
  reset:()=>{r.gen++;r.stop=false;r.pri=[]},setCur:c=>{r.cur=c},
  stats:()=>{const u=get().filter(s=>s.up);return{total:u.length,done:u.filter(s=>s.st==='done').length,busy:u.filter(s=>s.st==='busy').length,err:u.filter(s=>s.st==='err').length}}}}

const esc=s=>String(s).replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const thumb=src=>new Promise(ok=>{const im=new Image();im.onload=()=>{const k=Math.min(1,720/im.width),c=document.createElement('canvas');c.width=Math.round(im.width*k);c.height=Math.round(im.height*k);c.getContext('2d').drawImage(im,0,0,c.width,c.height);ok(c.toDataURL('image/jpeg',0.7))};im.onerror=()=>ok(null);im.src=src});
const idb={open:()=>new Promise((ok,no)=>{const q=indexedDB.open('easyread',1);q.onupgradeneeded=()=>q.result.createObjectStore('kv');q.onsuccess=()=>ok(q.result);q.onerror=no}),
 get:async k=>{const d=await idb.open();return new Promise(ok=>{const r=d.transaction('kv').objectStore('kv').get(k);r.onsuccess=()=>ok(r.result);r.onerror=()=>ok(null)})},
 set:async(k,v)=>{const d=await idb.open();return new Promise(ok=>{const t=d.transaction('kv','readwrite');t.objectStore('kv').put(v,k);t.oncomplete=()=>ok(1);t.onerror=()=>ok(0)})}};
const saveFile=async(name,text,type)=>{const blob=new Blob([text],{type:type+';charset=utf-8'});
 if(hasAI()){const d=await window.claude.use('downloads');if(d){await d.save({filename:name,data:blob});return}}
 const a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download=name;document.body.appendChild(a);a.click();setTimeout(()=>{URL.revokeObjectURL(a.href);a.remove()},1000)};
const copyText=async t=>{
 try{if(navigator.clipboard&&navigator.clipboard.writeText){await navigator.clipboard.writeText(t);return true}}catch(_){}
 try{const ta=document.createElement('textarea');ta.value=t;ta.style.cssText='position:fixed;left:-9999px';document.body.appendChild(ta);ta.select();const ok=document.execCommand('copy');ta.remove();return Boolean(ok)}catch(_){return false}
};
const buildNotes=async(S,ink)=>{
 const th=await Promise.all(S.map(s=>s.img?thumb(s.img):null));
 const li=a=>'<ul>'+a.map(x=>'<li>'+esc(x)+'</li>').join('')+'</ul>';
 let h='',m='# 易讀 EasyRead 雙語筆記\n\n匯出時間：'+new Date().toLocaleString('zh-TW')+'\n\n';
 if(DOC_SUMMARY&&(DOC_SUMMARY.overview||(DOC_SUMMARY.points&&DOC_SUMMARY.points.length))){
  h+='<div class="card" style="display:block;padding:14px;margin-bottom:16px"><div class="zh" style="padding:0"><b>整份講義重點總覽</b>'+(DOC_SUMMARY.overview?'<p>'+esc(DOC_SUMMARY.overview)+'</p>':'')+(DOC_SUMMARY.points&&DOC_SUMMARY.points.length?li(DOC_SUMMARY.points):'')+'</div></div>';
  m+='## 整份講義重點總覽\n\n'+(DOC_SUMMARY.overview?DOC_SUMMARY.overview+'\n\n':'')+((DOC_SUMMARY.points||[]).map(x=>'- '+x+'\n').join(''))+'\n';
 }
 S.forEach((s,i)=>{const n=i+1,en=(s.b||[]).map(x=>x[0]).filter(t=>t&&t[0]!=='('),zh=cleanZh(s.up?(s.zb||[]):(s.b||[]).map(x=>x[1]).filter(Boolean));
  const L=th[i]?'<img class="bg" src="'+th[i]+'">':'<div class="zh"><b>'+esc(s.t[0])+'</b>'+li(en)+'</div>';
  const iL=ink[i]?'<img class="ink" src="'+ink[i]+'">':'',iR=ink['z'+i]?'<img class="ink" src="'+ink['z'+i]+'">':'';
  h+='<div class="row"><div class="card" style="aspect-ratio:'+(s.ar||4/3)+'">'+L+iL+'</div><div class="card"><div class="zh"><b>'+n+'. '+esc(s.t[1])+'</b>'+(zh.length?li(zh):'<p>（尚未翻譯）</p>')+'</div>'+iR+'</div></div>';
  m+='## 第 '+n+' 張：'+s.t[1]+'\n\n**原文**\n\n'+(th[i]?'（原簡報為圖片，請見 .html 版的縮圖）\n':en.map(x=>'- '+x+'\n').join(''))+'\n**中文翻譯**\n\n'+(zh.length?zh.map(x=>'- '+x+'\n').join(''):'（尚未翻譯）\n')+'\n'});
 const css='body{font-family:-apple-system,"PingFang TC","Noto Sans TC",sans-serif;max-width:1000px;margin:auto;padding:16px;background:#F6F3EC;color:#1F2A37}h1{color:#1F3A5F;font-size:20px}.row{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin:0 0 16px;break-inside:avoid}.card{position:relative;background:#fff;border:1px solid #E2DCCD;border-radius:10px;overflow:hidden;display:flex;align-items:center;justify-content:center}.bg{width:100%;height:100%;object-fit:contain;display:block}.ink{position:absolute;left:0;top:0;width:100%;height:100%;mix-blend-mode:multiply}.zh{padding:12px;font-size:14px;line-height:1.7;width:100%;box-sizing:border-box}.zh b{display:block;text-align:center;margin-bottom:4px}ul{margin:6px 0 0;padding-left:18px}@media print{body{background:#fff}}';
 return {h:'<!doctype html><html lang="zh-Hant"><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>易讀雙語筆記</title><style>'+css+'</style><body><h1>易讀 EasyRead 雙語筆記</h1>'+h+'</body></html>',m}};
const slideCtx=i=>{const s=SLIDES[i];if(!s)return '';const en=(s.b||[]).map(x=>x[0]).filter(t=>t&&t[0]!=='('),zh=cleanZh(s.up?(s.zb||[]):(s.b||[]).map(x=>x[1]).filter(Boolean));return '【第 '+(i+1)+' 頁】'+(s.t?s.t[1]+' / '+s.t[0]:'')+'\n'+(en.length?'原文：\n'+en.join('\n')+'\n':'')+(zh.length?'中文：\n'+zh.join('\n'):'')};
const askAI=async(q,cur,hist)=>{
 const s=SLIDES[cur];
 const prompt='你是大學學習助教。根據下列講義內容回答學生的問題，使用繁體中文（台灣用語），先直接回答，再用白話補充解釋；講義沒寫到的內容要明說，不要編造。只回傳 JSON：{"answer":"回答"}。\n\n'+[cur-1,cur,cur+1].map(slideCtx).filter(Boolean).join('\n\n')+(hist.length?'\n\n【先前對話】\n'+hist.map(m=>(m.r==='u'?'學生：':'助教：')+m.t).join('\n'):'')+'\n\n【學生的問題】'+q;
 const blob=s&&s.img&&!(s.zb&&s.zb.length)&&!(s.b||[]).some(x=>x[0]&&x[0][0]!=='(')?(String(s.img).startsWith('data:')?d2b(s.img):imgFiles.get(s.img)):null;
 const imgData=blob?await shrink(blob):'';
 const o=await callWorker('ask',prompt,imgData);
 let a=o&&(o.answer||o.text);
 if(a&&typeof a==='object')a=Array.isArray(a)?a.map(String).join('\n'):JSON.stringify(a);
 if(!a)throw{code:'empty'};
 return String(a);
};

function Btn({c='',...p}){return html`<button ...${p} class=${'px-3 py-1.5 rounded-lg text-sm font-medium transition '+c}/>`}
function Modal({title,onClose,children,w='max-w-lg'}){return html`<div class="fixed inset-0 z-50 bg-black/40 flex items-center justify-center p-4" onClick=${onClose}>
<div class=${'bg-[#FBF9F4] rounded-2xl shadow-2xl w-full max-h-[90vh] overflow-auto p-6 '+w} onClick=${e=>e.stopPropagation()}>
<div class="flex justify-between items-center mb-4"><h2 class="text-xl font-bold text-[#1F3A5F]">${title}</h2><button onClick=${onClose} class="text-2xl text-gray-400 hover:text-gray-700">×</button></div>${children}</div></div>`}

function CropModal({src,isNew,onDone,onSkip}){
 const img=useRef(),dr=useRef(null),[r,setR]=useState({x:0.04,y:0.04,w:0.92,h:0.92});
 const pt=e=>{const b=img.current.getBoundingClientRect();return{px:e.clientX-b.left,py:e.clientY-b.top,W:b.width,H:b.height}};
 const down=e=>{if(!img.current)return;e.preventDefault();const q=pt(e),h=cropHit(r,q.px,q.py,q.W,q.H,28);if(!h)return;
  try{e.currentTarget.setPointerCapture(e.pointerId)}catch(_){}
  dr.current=Object.assign({},h,{sx:q.px,sy:q.py,r0:Object.assign({},r),W:q.W,H:q.H})};
 const move=e=>{const d=dr.current;if(!d)return;const q=pt(e);setR(cropApply(d,q.px,q.py))};
 const up=()=>{dr.current=null};
 const ok=()=>{const im=img.current;if(!im||!im.naturalWidth){onSkip();return}
  const nw=im.naturalWidth,nh=im.naturalHeight,sx=Math.round(r.x*nw),sy=Math.round(r.y*nh),sw=Math.max(8,Math.round(r.w*nw)),sh=Math.max(8,Math.round(r.h*nh)),k=Math.min(1,2400/Math.max(sw,sh)),c=document.createElement('canvas');
  c.width=Math.max(1,Math.round(sw*k));c.height=Math.max(1,Math.round(sh*k));const x=c.getContext('2d');x.fillStyle='#fff';x.fillRect(0,0,c.width,c.height);x.drawImage(im,sx,sy,sw,sh,0,0,c.width,c.height);
  try{onDone(c.toDataURL('image/jpeg',0.92),c.width/c.height)}catch(e){onSkip()}};
 const hs=[[0,0],[50,0],[100,0],[0,50],[100,50],[0,100],[50,100],[100,100]];
 return html`<${Modal} title="✂️ 裁切圖片（拖曳四角或四邊，把多餘邊邊截掉）" onClose=${onSkip} w="max-w-3xl">
  <div class="flex justify-center"><div style=${{position:'relative',display:'inline-block',lineHeight:0,maxWidth:'100%',overflow:'hidden',borderRadius:8,background:'#222'}}>
   <img ref=${img} src=${src} draggable="false" style=${{maxWidth:'100%',maxHeight:'58vh',display:'block',userSelect:'none',WebkitUserDrag:'none'}}/>
   <div style=${{position:'absolute',left:(r.x*100)+'%',top:(r.y*100)+'%',width:(r.w*100)+'%',height:(r.h*100)+'%',border:'2px solid #fff',boxShadow:'0 0 0 9999px rgba(0,0,0,.55)',pointerEvents:'none'}}>${hs.map(([a,b])=>html`<span key=${a+'-'+b} style=${{position:'absolute',left:a+'%',top:b+'%',width:16,height:16,marginLeft:-8,marginTop:-8,background:'#fff',border:'2px solid #1F3A5F',borderRadius:4}}></span>`)}</div>
   <div onPointerDown=${down} onPointerMove=${move} onPointerUp=${up} onPointerCancel=${up} style=${{position:'absolute',left:0,top:0,width:'100%',height:'100%',touchAction:'none',cursor:'crosshair'}}></div></div></div>
  <div class="flex flex-wrap gap-2 justify-center mt-3"><${Btn} c="text-white" style=${{background:NAVY}} onClick=${ok}>✂️ 確認裁切${isNew?'並開始翻譯':'並重新翻譯'}<//><${Btn} c="bg-white border border-[#E2DCCD] text-[#1F3A5F]" onClick=${()=>setR({x:0,y:0,w:1,h:1})}>全選<//><${Btn} c="bg-white border border-[#E2DCCD] text-[#1F3A5F]" onClick=${()=>setR({x:0.04,y:0.04,w:0.92,h:0.92})}>重設<//><${Btn} c="bg-white border border-[#E2DCCD] text-[#1F3A5F]" onClick=${onSkip}>${isNew?'略過，使用原圖':'取消'}<//></div><//>`}

function AskAI({cur}){
 const [msgs,setMsgs]=useState([]),[q,setQ]=useState(''),[busy,setBusy]=useState(false),box=useRef();
 useEffect(()=>{if(box.current)box.current.scrollTop=box.current.scrollHeight},[msgs,busy]);
 const send=async()=>{const t=q.trim();if(!t||busy)return;setQ('');const h=[...msgs,{r:'u',t}];setMsgs(h);setBusy(true);
  try{const a=await askAI(t,cur,h.slice(-7,-1));setMsgs([...h,{r:'a',t:a}]);AUTH.refreshUsage()}catch(e){setMsgs([...h,{r:'a',t:errMsg(e),err:1}])}setBusy(false)};
 return html`<div class="border-t border-[#E2DCCD] bg-[#FBF9F4] p-3 text-sm"><div class="font-semibold text-[#1F3A5F] mb-1">問問 AI 💬 <span class="font-normal text-xs text-gray-500">第 ${cur+1} 頁</span></div>
  <div ref=${box} class="max-h-44 overflow-auto space-y-2 mb-2">${msgs.map((m,i)=>html`<div key=${i} class=${'rounded-lg px-2.5 py-1.5 leading-relaxed '+(m.r==='u'?'bg-[#E3E9F2] ml-6':m.err?'bg-red-50 text-red-700 mr-6':'bg-white border border-[#E2DCCD] mr-6')} style=${{whiteSpace:'pre-wrap'}}>${m.t}</div>`)}${busy?html`<div class="text-xs text-gray-500">✨ AI 思考中…</div>`:null}</div>
  <div class="flex gap-2"><input value=${q} onChange=${e=>setQ(e.target.value)} onKeyDown=${e=>{if(e.key==='Enter'&&!e.nativeEvent.isComposing)send()}} placeholder="問這一頁的內容…" class="flex-1 min-w-0 border border-[#E2DCCD] rounded-lg px-2 py-1.5 bg-white"/><button onClick=${send} disabled=${busy} class="px-3 py-1.5 rounded-lg text-white disabled:opacity-50" style=${{background:NAVY}}>送出</button></div></div>`}

const canDrawPointer=(e,allowTouch)=>{
 if(e.pointerType==='pen')return true;
 if(e.pointerType==='touch')return Boolean(allowTouch);
 return true;
};
const drawSmoothSegment=(x,pts,sty,e)=>{
 const n=pts.length;if(!n)return;sty(x,e);x.beginPath();
 if(n===1){x.moveTo(pts[0][0],pts[0][1]);x.lineTo(pts[0][0]+0.01,pts[0][1]+0.01);x.stroke();return}
 if(n===2){x.moveTo(pts[0][0],pts[0][1]);x.lineTo(pts[1][0],pts[1][1]);x.stroke();return}
 x.moveTo(pts[0][0],pts[0][1]);
 for(let i=1;i<n-1;i++){const mx=(pts[i][0]+pts[i+1][0])*0.5,my=(pts[i][1]+pts[i+1][1])*0.5;x.quadraticCurveTo(pts[i][0],pts[i][1],mx,my)}
 x.lineTo(pts[n-1][0],pts[n-1][1]);x.stroke();
};

function Ink({i,w,h,an}){
 const cv=useRef(),st=useRef({}),d=an.ink[i];
 const cwPx=Math.max(1,Math.round(w)),chPx=Math.max(1,Math.round(h));
 const dpr=Math.min(2,typeof window!=='undefined'?(window.devicePixelRatio||1):1);
 useEffect(()=>{const c=cv.current;if(!c)return;
  c.width=Math.max(1,Math.round(cwPx*dpr));c.height=Math.max(1,Math.round(chPx*dpr));
  const x=c.getContext('2d');x.setTransform(dpr,0,0,dpr,0,0);x.clearRect(0,0,cwPx,chPx);
  if(d){const im=new Image();im.onload=()=>{x.setTransform(dpr,0,0,dpr,0,0);x.clearRect(0,0,cwPx,chPx);x.drawImage(im,0,0,cwPx,chPx)};im.src=d}
 },[cwPx,chPx,dpr,d]);
 const P=e=>{const r=cv.current.getBoundingClientRect();return[(e.clientX-r.left)*cwPx/Math.max(1,r.width),(e.clientY-r.top)*chPx/Math.max(1,r.height)]};
 const sty=(x,e)=>{x.lineCap='round';x.lineJoin='round';const w0=an.w||4;
  if(an.tool==='eraser'){x.globalCompositeOperation='destination-out';x.globalAlpha=1;x.lineWidth=w0*3+8}
  else if(an.tool==='hi'){x.globalCompositeOperation='source-over';x.globalAlpha=0.28;x.lineWidth=w0*2.5+4}
  else{x.globalCompositeOperation='source-over';x.globalAlpha=1;x.lineWidth=e.pointerType==='pen'&&e.pressure>0?Math.max(1,w0*(0.4+e.pressure*1.2)):w0}
  x.strokeStyle=an.col};
 const down=e=>{if(!an.on||!canDrawPointer(e,an.allowTouch))return;e.preventDefault();try{cv.current.setPointerCapture(e.pointerId)}catch(_){}
  const c=cv.current,x=c.getContext('2d');
  st.current={on:1,pid:e.pointerId,pts:[P(e)],base:an.tool==='hi'?x.getImageData(0,0,c.width,c.height):null};
  x.setTransform(dpr,0,0,dpr,0,0);drawSmoothSegment(x,st.current.pts,sty,e)};
 const move=e=>{const s=st.current;if(!s.on||(s.pid!=null&&e.pointerId!==s.pid))return;
  const c=cv.current,x=c.getContext('2d'),evs=e.getCoalescedEvents?e.getCoalescedEvents():[];
  (evs.length?evs:[e]).forEach(ev=>{if(!canDrawPointer(ev,an.allowTouch))return;const p=P(ev),last=s.pts[s.pts.length-1];if(!last||Math.hypot(p[0]-last[0],p[1]-last[1])>=0.6)s.pts.push(p)});
  x.setTransform(1,0,0,1,0,0);if(s.base)x.putImageData(s.base,0,0);else x.clearRect(0,0,c.width,c.height);
  x.setTransform(dpr,0,0,dpr,0,0);if(!s.base&&d){const im=new Image();im.src=d;if(im.complete&&im.naturalWidth)x.drawImage(im,0,0,cwPx,chPx)}
  drawSmoothSegment(x,s.pts,sty,e);x.globalAlpha=1;x.globalCompositeOperation='source-over'};
 const up=e=>{const s=st.current;if(!s.on||(e&&s.pid!=null&&e.pointerId!==s.pid))return;
  s.on=0;s.pid=null;s.base=null;const c=cv.current;if(!c)return;
  const out=document.createElement('canvas');out.width=cwPx;out.height=chPx;out.getContext('2d').drawImage(c,0,0,cwPx,chPx);
  an.stk.c.push({k:String(i),prev:d||null});if(an.stk.c.length>30)an.stk.c.shift();
  an.setInk(o=>({...o,[i]:out.toDataURL('image/png')}))};
 const activeDraw=Boolean(an.on&&an.allowTouch);
 return html`<canvas ref=${cv} onPointerDown=${down} onPointerMove=${move} onPointerUp=${up} onPointerCancel=${up} onLostPointerCapture=${up} onContextMenu=${e=>e.preventDefault()} style=${{position:'absolute',left:0,top:0,width:'100%',height:'100%',pointerEvents:an.on?'auto':'none',touchAction:activeDraw?'none':'pan-y',cursor:an.on?'crosshair':'default',mixBlendMode:'multiply',userSelect:'none',WebkitUserSelect:'none',WebkitTouchCallout:'none'}}/>`}

function Notes({cur,ink,setInk,allowTouch,setAllowTouch,onClose}){
 const cv=useRef(),st=useRef({}),[tool,setTool]=useState('pen'),[col,setCol]=useState('#1F3A5F');
 const dpr=Math.min(2,typeof window!=='undefined'?(window.devicePixelRatio||1):1);
 const sizeRef=useRef({w:600,h:220});
 useEffect(()=>{const c=cv.current;if(!c)return;const r=c.getBoundingClientRect();
  const w=Math.max(1,Math.round(r.width)),h=Math.max(1,Math.round(r.height));
  sizeRef.current={w,h};c.width=Math.round(w*dpr);c.height=Math.round(h*dpr);
  const x=c.getContext('2d');x.setTransform(dpr,0,0,dpr,0,0);x.clearRect(0,0,w,h);
  const d=ink[cur];if(d){const im=new Image();im.onload=()=>{x.setTransform(dpr,0,0,dpr,0,0);x.clearRect(0,0,w,h);x.drawImage(im,0,0,w,h)};im.src=d}
 },[cur,dpr]);
 const pos=e=>{const r=cv.current.getBoundingClientRect();return[(e.clientX-r.left)*sizeRef.current.w/Math.max(1,r.width),(e.clientY-r.top)*sizeRef.current.h/Math.max(1,r.height)]};
 const sty=(x,e)=>{x.lineCap='round';x.lineJoin='round';x.globalCompositeOperation=tool==='eraser'?'destination-out':'source-over';x.strokeStyle=col;x.lineWidth=tool==='eraser'?18:(e.pointerType==='pen'&&e.pressure>0?Math.max(1.2,1+e.pressure*4.2):2.5)};
 const down=e=>{if(!canDrawPointer(e,allowTouch))return;e.preventDefault();try{cv.current.setPointerCapture(e.pointerId)}catch(_){}
  const x=cv.current.getContext('2d');st.current={on:1,pid:e.pointerId,pts:[pos(e)]};
  x.setTransform(dpr,0,0,dpr,0,0);drawSmoothSegment(x,st.current.pts,sty,e)};
 const move=e=>{const s=st.current;if(!s.on||(s.pid!=null&&e.pointerId!==s.pid))return;
  const c=cv.current,x=c.getContext('2d'),evs=e.getCoalescedEvents?e.getCoalescedEvents():[];
  (evs.length?evs:[e]).forEach(ev=>{if(!canDrawPointer(ev,allowTouch))return;const p=pos(ev),last=s.pts[s.pts.length-1];if(!last||Math.hypot(p[0]-last[0],p[1]-last[1])>=0.6)s.pts.push(p)});
  x.setTransform(1,0,0,1,0,0);x.clearRect(0,0,c.width,c.height);
  x.setTransform(dpr,0,0,dpr,0,0);drawSmoothSegment(x,s.pts,sty,e);x.globalCompositeOperation='source-over'};
 const up=e=>{const s=st.current;if(!s.on||(e&&s.pid!=null&&e.pointerId!==s.pid))return;
  s.on=0;s.pid=null;const c=cv.current;if(!c)return;
  const {w,h}=sizeRef.current,out=document.createElement('canvas');out.width=w;out.height=h;out.getContext('2d').drawImage(c,0,0,w,h);
  setInk(o=>({...o,[cur]:out.toDataURL('image/png')}))};
 const clr=()=>{const c=cv.current,{w,h}=sizeRef.current;c.getContext('2d').setTransform(1,0,0,1,0,0);c.getContext('2d').clearRect(0,0,c.width,c.height);setInk(o=>({...o,[cur]:null}))};
 const B=(on,f,t)=>html`<button onClick=${f} class=${'px-2.5 py-1 rounded-lg border text-sm '+(on?'bg-[#1F3A5F] text-white':'bg-white border-[#E2DCCD]')}>${t}</button>`;
 return html`<div class="fixed bottom-0 left-0 right-0 z-40 bg-[#FBF9F4] border-t border-[#E2DCCD] shadow-2xl p-3" style=${{paddingBottom:'calc(12px + env(safe-area-inset-bottom,0px))'}}>
  <div class="flex flex-wrap items-center gap-2 mb-2"><b class="text-[#1F3A5F]">🧮 計算紙</b><span class="text-xs text-gray-500">${allowTouch?'手指＋Apple Pencil 皆可畫':'僅限 Apple Pencil 畫寫（防手掌誤觸）'}</span><div class="flex-1"></div>
   <button onClick=${()=>setAllowTouch(!allowTouch)} class=${'px-2.5 py-1 rounded-lg border text-xs font-medium '+(allowTouch?'bg-amber-100 border-amber-300 text-amber-900':'bg-[#E8EFEA] border-[#CFDCD3] text-[#1F3A5F]')}>${allowTouch?'✋ 手指畫寫：開':'✏ 限 Apple Pencil'}</button>
   ${B(tool==='pen',()=>setTool('pen'),'筆')}${B(tool==='eraser',()=>setTool('eraser'),'橡皮擦')}
   ${['#1F3A5F','#C0392B','#2E7D5B'].map(c=>html`<button key=${c} onClick=${()=>{setCol(c);setTool('pen')}} class=${'w-6 h-6 rounded-full border-2 '+(col===c&&tool==='pen'?'border-black':'border-white')} style=${{background:c}}></button>`)}
   ${B(0,clr,'清除')}${B(0,onClose,'收起')}</div>
  <canvas ref=${cv} onPointerDown=${down} onPointerMove=${move} onPointerUp=${up} onPointerCancel=${up} class="w-full h-[220px] rounded-lg bg-white border border-[#E2DCCD]" style=${{touchAction:allowTouch?'none':'pan-y'}}></canvas></div>`}

function Pricing2({onClose,toast,plan,setPlan,authSnap,onOpenAuth,canSwitchAdmin}){
 const [early,setEarly]=useState(true);
 const [busyCode,setBusyCode]=useState('');
 const dbPlans=authSnap&&authSnap.plans&&authSnap.plans.length?authSnap.plans:null;
 const P=dbPlans
  ?dbPlans.map(row=>({code:row.code,n:row.name,ic:row.code==='pro'?'💎':row.code==='basic'?'👑':'',p:early?row.price_early:row.price_formal,o:row.price_formal,period:row.period,pageLimit:row.page_limit,maxPages:row.max_file_pages,maxMb:row.max_file_mb,lock:row.lifetime_lock,f:[(row.period==='lifetime'?'一次性 ':'每月 ')+row.page_limit+' 頁翻譯額度','單檔上限 '+row.max_file_pages+' 頁 / '+row.max_file_mb+'MB','每日問答 '+row.ask_daily+' 次・重點測驗 '+row.study_daily+' 次',...(row.code==='basic'?['簡報標註與計算紙','可匯出雙語筆記檔']:[]),...(row.code==='pro'?['包含易讀通行證所有功能','解鎖重點專有名詞與每頁檢測題','整理整份檔案重點與全篇綜合測驗','內建資料夾整理功能']:[])]}))
  :[
    {code:'free',n:'免費體驗版',ic:'',p:0,o:0,period:'lifetime',pageLimit:15,maxPages:25,maxMb:15,lock:false,f:['一次性 15 頁翻譯額度','單檔上限 25 頁 / 15MB','基礎雙語對照']},
    {code:'basic',n:'易讀通行證',ic:'👑',p:early?69:109,o:109,period:'month',pageLimit:150,maxPages:80,maxMb:30,lock:true,f:['每月 150 頁翻譯額度','單檔上限 80 頁 / 30MB','簡報標註與計算紙','可匯出雙語筆記檔']},
    {code:'pro',n:'易讀通行證 Pro',ic:'💎',p:early?369:499,o:499,period:'month',pageLimit:1200,maxPages:200,maxMb:80,lock:true,f:['包含易讀通行證所有功能','每月 1,200 頁翻譯額度','解鎖重點專有名詞與每頁檢測題','整理整份檔案重點與全篇綜合測驗','內建資料夾整理功能']}
  ];
 const curCode=authSnap&&authSnap.usage&&authSnap.usage.plan;
 const activeIdx=curCode?Math.max(0,P.findIndex(x=>x.code===curCode)):plan;

 const applyAdminPlan=async i=>{
  const target=P[i];
  if(!target)return;
  const code=target.code||['free','basic','pro'][i]||'free';
  setBusyCode(code);
  try{
    if(sb&&authSnap&&authSnap.user&&authSnap.user.email){
      const {error}=await sb.rpc('admin_set_plan_by_email',{p_email:authSnap.user.email,p_plan_code:code});
      if(error){
        toast('後端切換失敗（請確認已執行 admin_set_plan_by_email）：'+error.message);
        setBusyCode('');
        return;
      }
      await AUTH.refreshUsage();
    }
    setPlan(i);
    toast('已切換為「'+target.n+'」');
  }finally{
    setBusyCode('');
  }
 };

 return html`<${Modal} title="易讀通行證方案" onClose=${onClose} w="max-w-4xl">
 <div class="flex flex-wrap gap-3 items-center mb-4 text-sm">
  <div class="inline-flex rounded-full bg-[#EFEBE1] p-1">${[[true,'試發行元老價'],[false,'正式版']].map(([v,l])=>html`<button key=${l} onClick=${()=>setEarly(v)} class=${'px-3 py-1 rounded-full '+(early===v?'bg-[#1F3A5F] text-white':'')}>${l}</button>`)}</div>
  ${authSnap&&authSnap.usage?html`<span class="text-xs text-gray-600">目前額度：${authSnap.usage.remaining} / ${authSnap.usage.limit} 頁 · 💎 ${authSnap.usage.extra_points||0} 點</span>`:null}
  ${canSwitchAdmin?html`<div class="flex flex-wrap items-center gap-2 bg-[#E8EFEA] px-3 py-1 rounded-full"><span class="text-xs font-semibold text-[#1F3A5F]">🛠 管理員切換方案：</span>${P.map((x,i)=>html`<button key=${x.code||i} disabled=${Boolean(busyCode)} onClick=${()=>applyAdminPlan(i)} class=${'px-2.5 py-0.5 rounded-full border text-xs '+(activeIdx===i?'bg-[#1F3A5F] text-white border-[#1F3A5F]':'bg-white border-[#CFDCD3] text-[#1F3A5F]')}>${busyCode===x.code?'切換中…':x.n}</button>`)}</div>`:null}
 </div>
 <div class="grid md:grid-cols-3 gap-4">${P.map((x,i)=>html`<div key=${x.code||i} class=${'rounded-2xl p-5 border '+(i===2?'bg-[#1F3A5F] text-white border-[#1F3A5F]':'bg-white border-[#E2DCCD]')}>
  <div class="font-bold">${x.ic} ${x.n} ${activeIdx===i?html`<span class="text-xs px-2 py-0.5 rounded-full bg-amber-300 text-[#1F3A5F]">目前身分</span>`:null}</div>
  <div class="my-2"><span class="text-3xl font-extrabold">NT$${x.p}</span>${x.p>0?html` <span class="text-sm opacity-80">/ 月</span>${early&&x.o>x.p?html` <span class="text-sm opacity-60 line-through ml-1">正式版 NT$${x.o}/月</span>`:null}`:null}</div>
  <ul class="space-y-1.5 text-sm mt-3">${x.f.map(f=>html`<li key=${f}>✓ ${f}</li>`)}</ul>
  ${i>0&&activeIdx!==i?html`<button onClick=${()=>{
    if(sb&&!(authSnap&&authSnap.user)){onClose();onOpenAuth&&onOpenAuth();toast('請先登入帳號');return}
    if(canSwitchAdmin){applyAdminPlan(i);onClose()}
    else{toast('請聯繫管理員開通方案');onClose()}
  }} class=${'mt-4 w-full py-2 rounded-xl font-bold '+(i===2?'bg-[#9DB8A8] text-[#13263F]':'bg-[#1F3A5F] text-white')}>${canSwitchAdmin?'立即切換此方案':'申請升級此方案'}<//>`:null}</div>`)}</div><//>`}

function DocExamModal({onClose,toast}){
 const [examType,setExamType]=useState('mini'); // 'mini' (~10) | 'full' (30)
 const [busy,setBusy]=useState(false);
 const [err,setErr]=useState('');
 const [questions,setQuestions]=useState(()=>DOC_EXAM_CACHE.mini||[]);
 const [picks,setPicks]=useState({});
 const [showAns,setShowAns]=useState(false);

 const targetCount=examType==='full'?30:10;
 const label=examType==='full'?'完整測驗（30 題）':'小測驗（約 10 題）';

 const generate=async(tp,force=false)=>{
  const cacheKey=tp==='full'?'full':'mini';
  const cnt=tp==='full'?30:10;
  const lbl=tp==='full'?'完整測驗（30題）':'小測驗（約10題）';
  if(!force&&Array.isArray(DOC_EXAM_CACHE[cacheKey])&&DOC_EXAM_CACHE[cacheKey].length){
    setQuestions(DOC_EXAM_CACHE[cacheKey]);setPicks({});setShowAns(false);setErr('');return;
  }
  setBusy(true);setErr('');setPicks({});setShowAns(false);
  try{
    if(!DOC_SUMMARY.done&&!DOC_SUMMARY.points.length){
      const sumRes=await withRetry(()=>docSummaryJson());
      DOC_SUMMARY={done:true,overview:sumRes.overview||'',points:sumRes.points||[],sections:sumRes.sections||[],quiz:sumRes.quiz||null};
    }
    const qs=await withRetry(()=>docExamJson(cnt,lbl));
    DOC_EXAM_CACHE[cacheKey]=qs;
    setQuestions(qs);
    AUTH.refreshUsage();
  }catch(e){
    const m=errMsg(e);
    setErr(m);
    toast(m);
  }finally{
    setBusy(false);
  }
 };

 useEffect(()=>{generate(examType,false)},[examType]);

 const correctCount=questions.reduce((acc,item,idx)=>acc+(picks[idx]===item.a?1:0),0);

 return html`<${Modal} title="📝 整份講義重點與試題" onClose=${onClose} w="max-w-3xl">
  <div class="flex flex-wrap items-center justify-between gap-2 mb-4 text-sm">
   <div class="inline-flex rounded-xl bg-[#EFEBE1] p-1">
    <button onClick=${()=>setExamType('mini')} class=${'px-3 py-1.5 rounded-lg font-medium '+(examType==='mini'?'bg-[#1F3A5F] text-white':'text-[#1F3A5F]')}>小測驗（約 10 題）</button>
    <button onClick=${()=>setExamType('full')} class=${'px-3 py-1.5 rounded-lg font-medium '+(examType==='full'?'bg-[#1F3A5F] text-white':'text-[#1F3A5F]')}>完整測驗（30 題）</button>
   </div>
   <button onClick=${()=>generate(examType,true)} disabled=${busy} class="px-3 py-1.5 rounded-lg border border-[#E2DCCD] bg-white text-[#1F3A5F] text-xs font-semibold hover:bg-[#EFEBE1] disabled:opacity-50">${busy?'產生中…':'↻ 重新出題'}</button>
  </div>

  ${(DOC_SUMMARY.overview||(DOC_SUMMARY.points&&DOC_SUMMARY.points.length))?html`<div class="p-3.5 rounded-xl bg-[#E8EFEA] border border-[#CFDCD3] mb-4 text-sm space-y-1.5">
   <div class="font-bold text-[#1F3A5F]">📌 整份講義核心重點</div>
   ${DOC_SUMMARY.overview?html`<div class="text-[#1F2A37]">${DOC_SUMMARY.overview}</div>`:null}
   ${(DOC_SUMMARY.points||[]).length?html`<ul class="list-disc pl-5 space-y-1 text-xs text-[#1F2A37]">${DOC_SUMMARY.points.map((pt,i)=>html`<li key=${i}>${pt}</li>`)}</ul>`:null}
  </div>`:null}

  ${busy?html`<div class="p-6 rounded-xl bg-white border border-[#E2DCCD] text-center text-sm text-gray-500">✨ AI 正在彙整全份講義並產生「${label}」，請稍候…</div>`:null}
  ${err&&!busy?html`<div class="p-4 rounded-xl bg-red-50 border border-red-200 text-sm text-red-700 space-y-2"><div>${err}</div><button onClick=${()=>generate(examType,true)} class="underline font-semibold">再試一次</button></div>`:null}

  ${!busy&&questions.length?html`<div class="space-y-4 text-sm">
   <div class="flex flex-wrap items-center justify-between gap-2 p-3 rounded-xl bg-white border border-[#E2DCCD]">
    <span class="font-semibold text-[#1F3A5F]">已作答 ${Object.keys(picks).length} / ${questions.length} 題（目標 ${targetCount} 題）</span>
    <div class="flex items-center gap-2">
     ${showAns?html`<span class="text-xs font-bold text-[#2E7D5B]">得分：${correctCount} / ${questions.length}</span>`:null}
     <${Btn} c="text-white" style=${{background:NAVY}} onClick=${()=>setShowAns(!showAns)}>${showAns?'隱藏答案與解析':'核對答案與解析'}<//>
    </div>
   </div>
   ${questions.map((item,idx)=>html`<div key=${idx} class="p-4 rounded-xl bg-white border border-[#E2DCCD] space-y-2">
    <div class="font-semibold text-[#1F3A5F]">Q${idx+1}. ${item.q}</div>
    <div class="space-y-1.5">${item.o.map((opt,oi)=>{
      const isPicked=picks[idx]===oi;
      const isRight=showAns&&oi===item.a;
      const isWrong=showAns&&isPicked&&oi!==item.a;
      return html`<button key=${oi} onClick=${()=>setPicks(prev=>({...prev,[idx]:oi}))} class=${'block w-full text-left px-3 py-2 rounded-lg border text-xs sm:text-sm '+(isRight?'bg-green-100 border-green-500 font-semibold':isWrong?'bg-red-50 border-red-400':isPicked?'bg-[#E3E9F2] border-[#1F3A5F]':'bg-[#FBF9F4] border-[#E2DCCD]')}>${String.fromCharCode(65+oi)}. ${opt}</button>`;
    })}</div>
    ${showAns?html`<div class="p-2.5 rounded-lg bg-[#F1F5F2] text-xs text-[#1F2A37]">✅ 正確答案：${String.fromCharCode(65+item.a)}${item.e?' — '+item.e:''}</div>`:null}
   </div>`)}
  </div>`:null}
 <//>`}

const cleanText=items=>{const t=items.map(i=>i.str).join(' ').replace(/[■□▫▯◻☐⬜]+/g,' ').replace(/(?:©|copyright)[^.]{0,120}?(?:all\s+)?rights\s+reserved\.?/ig,' ').replace(/\bpage\s*\d+\s*(?:\/|of)\s*\d+/ig,' ').replace(/(?:©|copyright)[^.]{0,80}/ig,' ').replace(/\s+/g,' ').trim();
 return t.split(/[.!?。]\s+/).map(s=>s.trim()).filter(s=>s.length>3&&!(s.length<80&&/copyright|©|rights reserved|^page\s*\d/i.test(s))).slice(0,18).map(s=>s.slice(0,220))};
const mk=(t0,t1,b,img,sum)=>({t:[t0,t1],b,img,sum:sum||'圖片已載入。',up:1,terms:[['Sample Term','範例名詞','AI 產生的專有名詞與定義將顯示在此。']],pts:['重點：AI 將自動整理這一頁的核心概念。'],q:{q:'下列何者最符合這一頁的主旨？',o:['選項 A','選項 B','選項 C'],a:0,e:'將依實際內容自動出題與解析。'}});

function Pane({lang,hl,setHl,refEl,onScroll,cw,an,tr}){
  return html`<div ref=${refEl} onScroll=${onScroll} class="h-full overflow-y-auto p-4 space-y-4 bg-[#EFEBE1]">
  <div class="text-xs font-semibold text-gray-500 tracking-widest">${lang==='en'?'ORIGINAL 原文':'中文翻譯'}</div>
  ${SLIDES.map((s,i)=>html`<section key=${i} style=${{width:cw,height:cw/(s.ar||4/3)}} class=${'relative mx-auto bg-[#FDFCF8] rounded-xl shadow-sm border border-[#E2DCCD] flex flex-col overflow-hidden '+(s.up?'p-2':'p-4')}>
    <div class="flex items-center justify-center gap-2 mb-2 shrink-0"><span class="text-xs px-2 py-0.5 rounded-full text-white" style=${{background:NAVY}}>P.${i+1}</span>
    <h3 class="font-bold text-lg text-[#1F3A5F] text-center leading-snug">${s.t[lang==='en'?0:1]}</h3></div>
    ${s.img&&lang==='en'?html`<img src=${s.img} alt=${s.t[0]} class="flex-1 min-h-0 w-full object-contain rounded-lg bg-white border border-[#E2DCCD]"/>`:null}
    <div class=${'flex-1 min-h-0 overflow-auto flex '+(s.up&&(s.img||lang==='zh')?'hidden':'')}><ul class="space-y-2 m-auto w-full max-w-[94%]">${s.b.map((p,j)=>{const id=i+'-'+j;return html`<li key=${j} onMouseEnter=${()=>setHl(id)} onMouseLeave=${()=>setHl(null)}
      class=${'flex gap-2 text-sm leading-relaxed cursor-default px-1 transition '+(hl===id?'hl':'')}><span style=${{color:SAGE}}>●</span><span>${p[lang==='en'?0:1]}</span></li>`})}</ul></div>
    ${s.up&&lang==='zh'?html`<div class="flex-1 min-h-0 overflow-auto flex px-2"><div class="m-auto w-full max-w-[94%] flex flex-col gap-2">${s.sum?html`<div class="text-sm font-semibold text-[#1F3A5F] leading-relaxed text-center">${s.sum}</div>`:null}${s.st===''&&!(s.zb||[]).length?html`<div class="text-xs text-gray-400">⏳ 排隊中，稍後自動翻譯</div>`:null}${s.st==='busy'?html`<div class="text-xs text-gray-500">${s.cd?'⏳ 伺服器稍忙，自動重試中（第 '+s.rt+' 次）…':'✨ 正在翻譯中…'+(s.rt?'（第 '+s.rt+' 次重試）':'')}</div>`:null}${s.st==='err'?html`<div class=${'text-xs '+(s.cool?'text-gray-500':'text-red-700')}>${s.err}</div>`:null}<div class="flex flex-wrap gap-2 justify-center"><button onClick=${()=>tr.run(i)} class="px-2.5 py-1 rounded-lg text-xs text-white" style=${{background:NAVY}}>✨ 生成中文譯文</button><button onClick=${()=>tr.paste(i)} class="px-2.5 py-1 rounded-lg text-xs border border-[#E2DCCD] bg-white text-[#1F3A5F]">📋 貼上本頁原文</button></div>${cleanZh(s.zb||[]).map((z,k)=>html`<div key=${k} class="flex gap-2 text-sm leading-relaxed"><span style=${{color:SAGE}}>●</span><span>${z}</span></div>`)}</div></div>`:null}
    <div style=${s.up?{display:'none'}:null} class="h-[84px] shrink-0 rounded-lg border border-dashed border-[#B9C8BF] bg-[#F1F5F2] p-2 flex items-center gap-3">
      <svg viewBox="0 0 100 60" class="h-full w-40"><line x1="8" y1="52" x2="95" y2="52" stroke="#9AA" /><line x1="8" y1="5" x2="8" y2="52" stroke="#9AA"/>
      <line x1="12" y1="10" x2="88" y2="46" stroke=${NAVY} stroke-width="2"/><line x1="12" y1="46" x2="88" y2="10" stroke=${SAGE} stroke-width="2"/><circle cx="50" cy="28" r="3.5" fill="#E0A030"/></svg>
      <span class="text-xs text-gray-600">${lang==='en'?'Figure: Demand (navy) vs Supply (green)':'圖表：需求（深藍）與供給（綠）'}</span></div>
  ${s.img&&lang==='en'?html`<button onClick=${()=>tr.crop(i)} class="absolute top-1.5 right-1.5 z-20 px-2 py-1 rounded-lg text-xs bg-white/95 border border-[#E2DCCD] text-[#1F3A5F] shadow-sm">✂️ 裁切圖片</button>`:null}<${Ink} i=${(lang==='en'?'':'z')+i} w=${cw} h=${cw/(s.ar||4/3)} an=${an}/></section>`)}</div>`}

function Assistant({cur,tab:tab0,setTab,fav,setFav,plan,onUp,ver,toast}){
  const locked=plan<2&&tab0>0,tab=locked?-1:tab0;
  const s=SLIDES[cur],[show,setShow]=useState(false),[pick,setPick]=useState(null);
  const [docBusy,setDocBusy]=useState(false),[docErr,setDocErr]=useState('');
  const [docShowQ,setDocShowQ]=useState(false),[docPick,setDocPick]=useState(null);
  useEffect(()=>{setShow(false);setPick(null)},[cur]);
  useEffect(()=>{setDocShowQ(false);setDocPick(null)},[ver]);
  const runDocSummary=async(force=false)=>{
    if(docBusy)return;
    if(!force&&DOC_SUMMARY.done&&DOC_SUMMARY.points.length)return;
    setDocBusy(true);setDocErr('');setDocShowQ(false);setDocPick(null);
    try{
      const o=await withRetry(()=>docSummaryJson());
      DOC_SUMMARY={done:true,overview:o.overview||'',points:o.points||[],sections:o.sections||[],quiz:o.quiz||null};
    }catch(e){setDocErr(errMsg(e));if(toast)toast(errMsg(e))}finally{setDocBusy(false)}
  };
  useEffect(()=>{if(tab===3&&!DOC_SUMMARY.done&&!docBusy&&!docErr){runDocSummary(false)}},[tab,ver]);
  const tabs=['本頁重點','必考專有名詞','模擬考題','整份重點'];
  const dq=DOC_SUMMARY.quiz;
  return html`<div class="h-full flex flex-col bg-[#FBF9F4]">
  <div class="p-3 border-b border-[#E2DCCD] font-bold text-[#1F3A5F] flex items-center justify-between">
    <span>🎓 AI 考前重點擷取器</span>
    <span class="text-xs font-normal text-gray-500">${tab===3?('共 '+SLIDES.length+' 頁'):('第 '+(cur+1)+' 頁')}</span>
  </div>
  <div class="flex border-b border-[#E2DCCD] text-xs">${tabs.map((t,i)=>html`<button key=${i} onClick=${()=>setTab(i)} class=${'flex-1 py-2 px-1 '+(tab0===i?'border-b-2 font-semibold text-[#1F3A5F] border-[#1F3A5F]':'text-gray-500')}>${t}</button>`)}</div>
  <div class="flex-1 overflow-auto p-4 space-y-3 text-sm">
  ${locked?html`<div class="text-center py-8 space-y-3"><div class="text-3xl">🔒</div><div>此功能為「易讀通行證 Pro」專屬</div><button class="px-4 py-2 rounded-xl text-white" style=${{background:NAVY}} onClick=${onUp}>查看升級方案</button></div>`:null}
  ${tab===0&&s.pts.map((p,i)=>html`<div key=${i} class="p-3 rounded-lg bg-[#E8EFEA]"><b style=${{color:NAVY}}>重點 ${i+1}</b><div class="mt-1">${p}</div></div>`)}
  ${tab===1&&s.terms.map((t,i)=>{const k=cur+'-'+i,on=fav.has(k);return html`<div key=${i} class="p-3 rounded-lg bg-white border border-[#E2DCCD]">
    <div class="flex justify-between"><div><b class="text-[#1F3A5F]">${t[0]}</b> <span>${t[1]}</span></div>
    <button onClick=${()=>{const n=new Set(fav);on?n.delete(k):n.add(k);setFav(n)}} class=${on?'text-amber-500':'text-gray-300'} title="收藏">★</button></div>
    <div class="text-gray-600 mt-1">${t[2]}</div></div>`})}
  ${tab===2&&html`<div><div class="font-medium mb-3">${s.q.q}</div>
    ${s.q.o.map((o,i)=>html`<button key=${i} onClick=${()=>setPick(i)} class=${'block w-full text-left p-2.5 mb-2 rounded-lg border '+(show&&i===s.q.a?'bg-green-100 border-green-400':pick===i?'bg-[#E3E9F2] border-[#1F3A5F]':'bg-white border-[#E2DCCD]')}>${String.fromCharCode(65+i)}. ${o}</button>`)}
    <${Btn} c="text-white mt-1" style=${{background:NAVY}} onClick=${()=>setShow(!show)}>${show?'隱藏解答':'顯示解答'}<//>
    ${show&&html`<div class="mt-3 p-3 rounded-lg bg-[#E8EFEA]">✅ 正確答案：${String.fromCharCode(65+s.q.a)}<br/>${s.q.e}</div>`}</div>`}
  ${tab===3&&html`<div class="space-y-3">
    ${docBusy?html`<div class="p-4 rounded-xl bg-white border border-[#E2DCCD] text-xs text-gray-500">✨ AI 正在通讀整份講義並整理重點…</div>`:null}
    ${!docBusy&&DOC_SUMMARY.overview?html`<div class="p-3 rounded-xl bg-white border border-[#E2DCCD]"><div class="text-xs font-semibold text-[#7C9A8A] mb-1">整份核心主旨</div><div class="leading-relaxed text-[#1F2A37]">${DOC_SUMMARY.overview}</div></div>`:null}
    ${!docBusy&&(DOC_SUMMARY.points||[]).map((p,i)=>html`<div key=${i} class="p-3 rounded-lg bg-[#E8EFEA]"><b style=${{color:NAVY}}>全篇重點 ${i+1}</b><div class="mt-1 leading-relaxed">${p}</div></div>`)}
    ${!docBusy&&dq?html`<div class="pt-2 border-t border-[#E2DCCD] space-y-2">
      <div class="text-xs font-semibold text-[#1F3A5F]">📝 整份綜合測驗</div>
      <div class="font-medium leading-relaxed">${dq.q}</div>
      ${dq.o.map((o,i)=>html`<button key=${i} onClick=${()=>setDocPick(i)} class=${'block w-full text-left p-2.5 rounded-lg border '+(docShowQ&&i===dq.a?'bg-green-100 border-green-400':docPick===i?'bg-[#E3E9F2] border-[#1F3A5F]':'bg-white border-[#E2DCCD]')}>${String.fromCharCode(65+i)}. ${o}</button>`)}
      <${Btn} c="text-white mt-1" style=${{background:NAVY}} onClick=${()=>setDocShowQ(!docShowQ)}>${docShowQ?'隱藏解答':'顯示解答'}<//>
      ${docShowQ?html`<div class="p-3 rounded-lg bg-[#E8EFEA] text-xs leading-relaxed">✅ 正確答案：${String.fromCharCode(65+dq.a)}<br/>${dq.e}</div>`:null}
    </div>`:null}
  </div>`}
  </div></div>`}

function FavModal({fav,setFav,toast,onClose}){
 const items=[];
 SLIDES.forEach((s,i)=>{(s.terms||[]).forEach((t,j)=>{const k=i+'-'+j;if(fav.has(k))items.push({k,page:i+1,en:t[0],zh:t[1],def:t[2]})})});
 const copyAll=async()=>{
  if(!items.length)return;
  const txt=items.map((x,idx)=>(idx+1)+'. '+x.en+'（'+x.zh+'） - '+x.def+' [第'+x.page+'頁]').join('\n');
  const ok=await copyText(txt);
  toast(ok?'已複製全部 '+items.length+' 個收藏名詞':'複製失敗，請手動選取');
 };
 return html`<${Modal} title="★ 收藏名詞" onClose=${onClose} w="max-w-xl">
  <div class="flex items-center justify-between gap-2 mb-3 text-xs text-gray-600">
   <span>共收藏 ${items.length} 個名詞</span>
   ${items.length?html`<button onClick=${copyAll} class="px-2.5 py-1 rounded-lg border border-[#E2DCCD] bg-white text-[#1F3A5F] hover:bg-[#EFEBE1]">📋 一鍵複製全部</button>`:null}
  </div>
  ${items.length?html`<div class="space-y-2.5 text-sm">${items.map(x=>html`<div key=${x.k} class="p-3 rounded-xl bg-white border border-[#E2DCCD] flex items-start justify-between gap-3">
   <div class="min-w-0">
    <div class="flex flex-wrap items-center gap-2"><b class="text-[#1F3A5F]">${x.en}</b><span>${x.zh}</span><span class="text-xs px-2 py-0.5 rounded-full bg-[#E8EFEA] text-[#1F3A5F]">第 ${x.page} 頁</span></div>
    <div class="text-gray-600 mt-1 leading-relaxed">${x.def}</div>
   </div>
   <button onClick=${()=>{const n=new Set(fav);n.delete(x.k);setFav(n);toast('已取消收藏')}} class="text-amber-500 text-lg shrink-0" title="取消收藏">★</button>
  </div>`)}</div>`:html`<div class="p-6 rounded-xl bg-white border border-[#E2DCCD] text-center text-sm text-gray-500 space-y-1"><div>目前還沒有收藏的名詞</div><div class="text-xs">打開右側 AI 面板的「必考專有名詞」，點 ★ 即可收藏到這裡。</div></div>`}
 <//>`}

function AuthModal({onClose,toast,authSnap,onAuthReq}){
  const [mode,setMode]=useState('login');
  const [email,setEmail]=useState('');
  const [pw,setPw]=useState('');
  const [busy,setBusy]=useState(false);
  const [info,setInfo]=useState('');

  if(!sb){
    return html`<${Modal} title="註冊 / 登入" onClose=${onClose} w="max-w-sm">
      <div class="space-y-3">
        <input value=${email} onChange=${e=>setEmail(e.target.value)} placeholder="學校 Email" class="w-full p-2.5 rounded-lg border border-[#E2DCCD] bg-white"/>
        <input type="password" value=${pw} onChange=${e=>setPw(e.target.value)} placeholder="設定密碼" class="w-full p-2.5 rounded-lg border border-[#E2DCCD] bg-white"/>
        <button class="w-full py-2.5 rounded-xl text-white font-bold" style=${{background:NAVY}} onClick=${()=>{onAuthReq&&onAuthReq(email.trim()||'同學');onClose();toast('已登入 🎉')}}>本機測試登入</button>
      </div>
    <//>`;
  }

  const u=authSnap&&authSnap.user;
  if(u){
    const usg=authSnap&&authSnap.usage;
    return html`<${Modal} title="會員帳號資訊" onClose=${onClose} w="max-w-md">
      <div class="space-y-3 text-sm">
        <div class="p-3 rounded-xl bg-white border border-[#E2DCCD] space-y-1">
          <div><b class="text-[#1F3A5F]">登入信箱：</b>${u.email}</div>
          <div><b class="text-[#1F3A5F]">目前方案：</b>${(usg&&usg.plan_name)||'免費體驗版'}（${(usg&&usg.plan)||'free'}）</div>
          ${usg?html`<div><b class="text-[#1F3A5F]">剩餘頁數：</b>${usg.remaining} / ${usg.limit} 頁</div><div><b class="text-[#1F3A5F]">加購點數：</b>${usg.extra_points||0} 點</div>`:null}
        </div>
        <div class="flex gap-2">
          <${Btn} c="flex-1 bg-white border border-[#E2DCCD] text-[#1F3A5F]" onClick=${async()=>{await AUTH.refreshUsage();toast('已更新最新額度')}}>重新整理額度<//>
          <${Btn} c="flex-1 text-white" style=${{background:'#991B1B'}} onClick=${async()=>{await sb.auth.signOut();toast('已登出');onClose()}}>登出<//>
        </div>
      </div>
    <//>`;
  }

  const submit=async e=>{
    e.preventDefault();
    const em=email.trim(),p=pw;
    if(!em||!p){setInfo('請輸入 Email 與密碼');return}
    setBusy(true);setInfo('');
    try{
      if(mode==='signup'){
        const {data,error}=await sb.auth.signUp({email:em,password:p});
        if(error)throw error;
        if(data&&data.session){await AUTH.refreshUsage();toast('註冊並登入成功 🎉');onClose()}
        else setInfo('註冊成功！請到信箱點擊驗證連結後再登入。');
      }else{
        const {error}=await sb.auth.signInWithPassword({email:em,password:p});
        if(error)throw error;
        await AUTH.refreshUsage();toast('登入成功 🎉');onClose();
      }
    }catch(err){setInfo((err&&err.message)||'驗證失敗')}finally{setBusy(false)}
  };

  return html`<${Modal} title=${mode==='login'?'登入易讀 EasyRead':'註冊新帳號'} onClose=${onClose} w="max-w-sm">
    <div class="flex rounded-xl bg-[#EFEBE1] p-1 mb-4 text-sm">
      <button type="button" onClick=${()=>{setMode('login');setInfo('')}} class=${'flex-1 py-1.5 rounded-lg '+(mode==='login'?'bg-[#1F3A5F] text-white font-semibold':'')}>登入</button>
      <button type="button" onClick=${()=>{setMode('signup');setInfo('')}} class=${'flex-1 py-1.5 rounded-lg '+(mode==='signup'?'bg-[#1F3A5F] text-white font-semibold':'')}>註冊</button>
    </div>
    <form onSubmit=${submit} class="space-y-3 text-sm">
      <input type="email" value=${email} onChange=${e=>setEmail(e.target.value)} placeholder="學校或個人 Email" required class="w-full p-2.5 rounded-lg border border-[#E2DCCD] bg-white"/>
      <input type="password" value=${pw} onChange=${e=>setPw(e.target.value)} placeholder="密碼（至少 6 碼）" required class="w-full p-2.5 rounded-lg border border-[#E2DCCD] bg-white"/>
      ${info?html`<div class="p-2.5 rounded-lg bg-amber-50 border border-amber-200 text-amber-900 text-xs">${info}</div>`:null}
      <button type="submit" disabled=${busy} class="w-full py-2.5 rounded-xl text-white font-bold disabled:opacity-50" style=${{background:NAVY}}>${busy?'處理中…':mode==='login'?'登入':'註冊帳號'}</button>
    </form>
  <//>`;
}

function App(){
  const [authSnap,setAuthSnap]=useState(()=>AUTH.snapshot());
  useEffect(()=>{AUTH.init();return AUTH.subscribe(setAuthSnap)},[]);

  const [swap,setSwap]=useState(false),[sync,setSync]=useState(true),[hl,setHl]=useState(null),[cur,setCur]=useState(0);
  const [open,setOpen]=useState(false),[tab,setTab]=useState(0),[modal,setModal]=useState(null),[localUser,setLocalUser]=useState(null);
  const [fav,setFav]=useState(new Set()),[split,setSplit]=useState(50),[msg,setMsg]=useState(null);
  const A=useRef(),B=useRef(),box=useRef(),drag=useRef(false),urls=useRef([]);
  const [quotaS,setQuota]=useState(15),[plan,setPlan]=useState(0),[noteOpen,setNoteOpen]=useState(false),[ink,setInk]=useState({}),[notice,setNotice]=useState(null),[menu,setMenu]=useState(false),[pi,setPi]=useState(null),[paste1,setPaste1]=useState('');
  const [ann,setAnn]=useState({on:false,tool:'pen',col:'#E53935',w:4,allowTouch:false}),[annInk,setAnnInk]=useState({}),[stk]=useState(()=>({c:[]})),[crop,setCrop]=useState(null),[lib,setLib]=useState([]),[fSel,setFSel]=useState(''),[fName,setFName]=useState(''),[sName,setSName]=useState(''),[ren,setRen]=useState(null),[renV,setRenV]=useState(''),[del,setDel]=useState(null),[bw,setBw]=useState(900),[ver,setVer]=useState(0);
  const [mode,setMode]=useState('single');
  const gridRef=useRef('single'),lastFile=useRef(null);

  const user=authSnap.user||(sb?null:localUser);
  const canSwitchAdmin=Boolean(!sb||(user&&isAdminEmail(user.email)));
  const effectivePlanIdx=authSnap.usage
    ?(authSnap.usage.plan==='pro'?2:authSnap.usage.plan==='basic'?1:0)
    :plan;
  const remainingPages=authSnap.usage
    ?Number(authSnap.usage.remaining||0)
    :(effectivePlanIdx>0?999:quotaS);
  const curLimits=authSnap.usage
    ?[Number(authSnap.usage.max_file_pages||25),Number(authSnap.usage.max_file_mb||15)]
    :LIM[effectivePlanIdx];

  const toast=t=>{if(/不支援|無法|失敗|請改|超過|掃描|沒有可擷取|已用完/.test(t)){setNotice(t);return}setMsg(t);setTimeout(()=>setMsg(null),2600)};
  useEffect(()=>{const mv=e=>{if(!drag.current)return;const r=box.current.getBoundingClientRect();setSplit(Math.min(75,Math.max(25,(e.clientX-r.left)/r.width*100)))};
   const up=()=>drag.current=false;window.addEventListener('pointermove',mv);window.addEventListener('pointerup',up);return()=>{window.removeEventListener('pointermove',mv);window.removeEventListener('pointerup',up)}},[]);
  const scroll=(me,other)=>()=>{const m=me.current;setCur(curAt(m.scrollTop));if(sync&&other.current&&other.current.scrollTop!==m.scrollTop)other.current.scrollTop=m.scrollTop};
  useEffect(()=>{const f=()=>box.current&&setBw(box.current.clientWidth);f();const ro=new ResizeObserver(f);ro.observe(box.current);return()=>ro.disconnect()},[]);
  const cw=Math.max(160,Math.floor(Math.min(split,100-split)/100*bw-52));
  const curAt=st=>{let a=0;for(let i=0;i<SLIDES.length;i++){const h=cw/(SLIDES[i].ar||4/3)+16;if(st<a+h*0.6)return i;a+=h}return SLIDES.length-1};
  const lang=[swap?'zh':'en',swap?'en':'zh'];
  const an={on:ann.on,tool:ann.tool,col:ann.col,w:ann.w,allowTouch:ann.allowTouch,ink:annInk,setInk:setAnnInk,stk};
  const undo=()=>{const e=stk.c.pop();if(!e)return;setAnnInk(o=>({...o,[e.k]:e.prev}))};

  const E=useRef(null);
  if(!E.current)E.current=makeEngine(()=>SLIDES,bufNotify(setVer),Object.assign({},ENGOPT,{
    onQuota:(m)=>{setModal('pricing');toast(m||'翻譯額度已用完');AUTH.refreshUsage()}
  }));
  E.current.setCur(cur);
  const tr={run:E.current.run,crop:i=>setCrop({kind:'slide',i}),paste:i=>{setPi(i);setPaste1('');setModal('pasteOne')},retryAll:()=>{E.current.r.stop=false;E.current.retryAll()}};
  const prog=E.current.stats();

  const loadCloudLib=async()=>{
    if(!sb||!authSnap.user)return;
    try{
      const [{data:fs,error:fe},{data:its,error:ie}]=await Promise.all([
        sb.from('folders').select('*').order('created_at',{ascending:true}),
        sb.from('study_items').select('*').order('updated_at',{ascending:false})
      ]);
      if(fe||ie)return;
      const byFolder=new Map();
      (fs||[]).forEach(f=>byFolder.set(f.id,{id:f.id,name:f.name,items:[]}));
      const uncategorized={id:'__uncat__',name:'未分類',items:[]};
      (its||[]).forEach(row=>{
        const c=row.content||{};
        const item={id:row.id,name:row.title,ts:new Date(row.updated_at||row.created_at||Date.now()).getTime(),slides:Array.isArray(c.slides)?c.slides:[],docSummary:c.docSummary||null};
        if(row.folder_id&&byFolder.has(row.folder_id))byFolder.get(row.folder_id).items.push(item);
        else uncategorized.items.push(item);
      });
      const list=Array.from(byFolder.values());
      if(uncategorized.items.length)list.push(uncategorized);
      setLib(list);
      if(list.length&&!fSel)setFSel(list[0].id);
    }catch(_){}
  };

  useEffect(()=>{
    if(sb&&authSnap.user){loadCloudLib()}
    else{idb.get('lib').then(v=>{if(Array.isArray(v))setLib(v)}).catch(()=>{})}
  },[authSnap.user]);

  const cropDone=(dataUrl,ar)=>{const c=crop;setCrop(null);if(!c)return;
   if(c.kind==='new'){urls.current.forEach(u=>URL.revokeObjectURL(u));urls.current=[c.url];const sl=mk(c.name,'圖片：'+c.name,[['(image)','']],dataUrl||c.url);if(dataUrl)sl.ar=ar;use([sl]);toast(dataUrl?'已裁切並開始翻譯：'+c.name:'已載入圖片：'+c.name);return}
   if(!dataUrl)return;const s=SLIDES[c.i];if(!s)return;
   s.img=dataUrl;s.ar=ar;s.paste='';s.b=[['(image)','']];s.st='';s.zb=[];s.sum='';s.err='';s.cool=false;s.cd=false;s.rt=0;s.sd=0;s.t=[s.t[0],'第 '+(c.i+1)+' 張'];resetDocSummary();
   stk.c=stk.c.filter(e=>e.k!==String(c.i));setAnnInk(o=>({...o,[c.i]:null}));
   E.current.run(c.i);toast('已套用裁切，正在重新翻譯第 '+(c.i+1)+' 頁')};

  const upd=f=>{const n=f(lib);setLib(n);if(!sb||!authSnap.user)idb.set('lib',n).catch(()=>{})};

  const addFolder=async()=>{const n=fName.trim();if(!n)return;
    if(sb&&authSnap.user){
      if(!authSnap.canFolders){setModal('pricing');toast('目前方案無法新增資料夾，請升級 Pro');return}
      const {data,error}=await sb.from('folders').insert({name:n}).select().single();
      if(error){toast('新增資料夾失敗：'+error.message);return}
      setLib(l=>[...l,{id:data.id,name:data.name,items:[]}]);setFSel(data.id);setFName('');toast('已建立資料夾「'+data.name+'」');return;
    }
    upd(l=>[...l,{id:Date.now().toString(36),name:n,items:[]}]);setFName('')};

  const saveDeck=async()=>{const idx=SLIDES.map((s,i)=>i).filter(i=>SLIDES[i].up&&SLIDES[i].st==='done');
   if(!idx.length){toast('目前沒有已翻譯完成的講義可儲存');return}
   const title=sName.trim()||'未命名講義';
   const sl=await Promise.all(idx.map(async i=>{const s=SLIDES[i];return{t:s.t,ar:s.ar,img:s.img?await thumb(s.img):null,b:s.img?[['(No text)','']]:s.b,zb:s.zb,pts:s.pts,terms:s.terms,q:s.q,ink:annInk[i]||null,inkZ:annInk['z'+i]||null}}));
   const ds=(DOC_SUMMARY&&DOC_SUMMARY.done)?DOC_SUMMARY:null;
   if(sb&&authSnap.user){
     if(!authSnap.canFolders){setModal('pricing');toast('目前方案無法儲存至資料夾，請升級 Pro');return}
     const rawFid=fSel||(lib[0]&&lib[0].id)||null;
     const folder_id=(rawFid&&rawFid!=='__uncat__')?rawFid:null;
     const {error}=await sb.from('study_items').insert({folder_id,title,kind:'bilingual',page_count:sl.length,content:{slides:sl,docSummary:ds}});
     if(error){toast('儲存失敗：'+error.message);return}
     setSName('');await loadCloudLib();toast('已儲存至雲端資料夾（'+sl.length+' 張）');return;
   }
   if(!lib.length){toast('請先建立一個科目資料夾');return}
   const fid=fSel||lib[0].id;
   const it={id:Date.now().toString(36),name:title,ts:Date.now(),slides:sl,docSummary:ds};
   upd(l=>l.map(f=>f.id===fid?{...f,items:[...f.items,it]}:f));setSName('');toast('已儲存至資料夾（'+sl.length+' 張）')};

  const openItem=it=>{SLIDES=it.slides.map(x=>({up:1,st:'done',sd:1,t:x.t,ar:x.ar,img:x.img,b:x.b,zb:x.zb,sum:'',pts:x.pts,terms:x.terms,q:x.q}));
   DOC_SUMMARY=(it.docSummary&&it.docSummary.done)?Object.assign({quiz:null},it.docSummary):resetDocSummary();
   const k={};it.slides.forEach((x,i)=>{if(x.ink)k[i]=x.ink;if(x.inkZ)k['z'+i]=x.inkZ});stk.c=[];setAnnInk(k);setCur(0);setTab(0);E.current.reset();setVer(v=>v+1);setModal(null);toast('已開啟「'+it.name+'」')};

  const doRen=async()=>{const [kd,a,b]=ren.split(':'),v=renV.trim();
   if(v){
     if(sb&&authSnap.user){
       if(kd==='f'){const {error}=await sb.from('folders').update({name:v}).eq('id',a);if(error){toast('重新命名失敗：'+error.message);return}}
       else if(kd==='i'){const {error}=await sb.from('study_items').update({title:v}).eq('id',b);if(error){toast('重新命名失敗：'+error.message);return}}
     }
     upd(l=>l.map(f=>kd==='f'&&f.id===a?{...f,name:v}:kd==='i'&&f.id===a?{...f,items:f.items.map(x=>x.id===b?{...x,name:v}:x)}:f));
   }
   setRen(null)};

  const doDel=async k=>{if(del!==k){setDel(k);return}const [kd,a,b]=k.split(':');
   if(sb&&authSnap.user){
     if(kd==='f'){const {error}=await sb.from('folders').delete().eq('id',a);if(error){toast('刪除失敗：'+error.message);return}}
     else if(kd==='i'){const {error}=await sb.from('study_items').delete().eq('id',b);if(error){toast('刪除失敗：'+error.message);return}}
   }
   upd(l=>kd==='f'?l.filter(f=>f.id!==a):l.map(f=>f.id===a?{...f,items:f.items.filter(x=>x.id!==b)}:f));setDel(null)};

  const printHtml=h=>{const f=document.createElement('iframe');f.style.cssText='position:fixed;right:0;bottom:0;width:0;height:0;border:0';document.body.appendChild(f);f.onload=()=>{try{f.contentWindow.focus();f.contentWindow.print()}catch(e){toast('此環境無法直接列印，請先下載 .html，用 Safari 開啟後按分享 → 列印 → 存成 PDF')}setTimeout(()=>f.remove(),60000)};f.srcdoc=h};
  const doExport=async k=>{try{toast('正在整理筆記…');const {h,m}=await buildNotes(SLIDES,annInk);
   if(k==='html'){await saveFile('易讀雙語筆記.html',h,'text/html');toast('已送出「易讀雙語筆記.html」')}
   else if(k==='md'){await saveFile('易讀雙語筆記.md',m,'text/markdown');toast('已送出「易讀雙語筆記.md」')}
   else printHtml(h)}catch(e){toast('匯出失敗，請再試一次')}};

  useEffect(()=>{E.current.pump()},[cur]);
  useEffect(()=>{if(!open)return;const tm=setTimeout(()=>{const s=SLIDES[cur];if(!s||!s.up||s.st!=='done'||s.sd)return;s.sd=1;
   (async()=>{try{const o=await withRetry(()=>studyJson('標題：'+s.t[1]+'\n譯文：\n'+s.zb.join('\n')));
    if(Array.isArray(o.points)&&o.points.length)s.pts=o.points.map(String);
    s.terms=(Array.isArray(o.terms)?o.terms:[]).map(t=>[String(t.en||''),String(t.zh||''),String(t.def||'')]);
    const q=o.quiz;if(q&&q.q&&Array.isArray(q.options)&&q.options.length>1)s.q={q:String(q.q),o:q.options.map(String),a:Math.min(q.options.length-1,Math.max(0,Number(q.answer)||0)),e:String(q.explain||'')};
    setVer(v=>v+1)}catch(e){s.sd=0}})()},700);return()=>clearTimeout(tm)},[open,cur,ver]);

  const checkLoginBeforeTranslate=()=>{
    if(sb&&!authSnap.user){setModal('auth');toast('請先登入帳號後再開始翻譯');return false}
    return true;
  };

  const readPptx=async(f,free)=>{
   if(!free&&!checkLoginBeforeTranslate())return;
   const mb=f.size/(1024*1024);
   if(mb>curLimits[1]){setModal('pricing');toast('檔案超過目前方案的 '+curLimits[1]+'MB 上限');return}
   toast('正在讀取 PPTX…');
   try{const Z=await loadZip();const z=await Z.loadAsync(await f.arrayBuffer());
    const names=Object.keys(z.files).filter(k=>/^ppt\/slides\/slide\d+\.xml$/.test(k)).sort((a,b)=>a.match(/\d+/)[0]-b.match(/\d+/)[0]);
    if(!names.length)throw 0;
    if(names.length>curLimits[0]){setModal('pricing');toast('此檔案共 '+names.length+' 頁，超過目前方案的 '+curLimits[0]+' 頁上限');return}
    const out=[];
    for(let i=0;i<names.length;i++){const x=await z.files[names[i]].async('string');
     const ps=(x.match(/<a:p>[\s\S]*?<\/a:p>/g)||[]).map(p=>(p.match(/<a:t>([^<]*)<\/a:t>/g)||[]).map(t=>t.replace(/<[^>]+>/g,'')).join('')).map(s=>s.replace(/&amp;/g,'&').replace(/&lt;/g,'<').replace(/&gt;/g,'>').trim()).filter(s=>s.length>1);
     out.push(textSlide(i+1,ps))}
    use(out,free);lastFile.current=f;toast('已讀取 PPTX：共 '+names.length+' 張')
   }catch(err){toast('PPTX 無法解析，請改存成 PDF 或圖片。')}};

  const noQuota=()=>{setModal('pricing');toast('目前方案的翻譯額度已用完')};
  const use=(arr,free)=>{arr.forEach(s=>enrich(s));resetDocSummary();setNotice(null);setAnnInk({});stk.c=[];E.current.reset();setTimeout(()=>E.current.pump(),50);SLIDES=arr;setCur(0);setTab(0);setVer(v=>v+1);if(!free&&!sb&&effectivePlanIdx===0)setQuota(q=>Math.max(0,q-1));requestAnimationFrame(()=>[A,B].forEach(r=>{if(r.current)r.current.scrollTop=0}))};

  const pickImg=e=>{const f=e.target.files&&e.target.files[0];e.target.value='';if(!f)return;
   if(!f.type.startsWith('image/')){toast('請選擇圖片檔（JPG / PNG / WebP）');return}
   if(!checkLoginBeforeTranslate())return;
   if(!sb&&effectivePlanIdx===0&&quotaS<=0)return noQuota();
   const mb=f.size/(1024*1024);
   if(mb>curLimits[1]){setModal('pricing');toast('圖片超過目前方案的 '+curLimits[1]+'MB 上限');return}
   const url=URL.createObjectURL(f);imgFiles.set(url,f);setCrop({kind:'new',url,name:f.name});toast('可先拖曳裁掉多餘邊邊，再開始翻譯')};

  const pickDoc=async(e,free)=>{const f=e.target.files&&e.target.files[0];e.target.value='';if(!f)return;
   if(!free&&!checkLoginBeforeTranslate())return;
   const n=f.name.toLowerCase();
   if(/\.pptx$/.test(n)){await readPptx(f,free);return}if(/\.ppt$/.test(n)){toast('目前不支援直接解析 PowerPoint，請改存成 PDF 或圖片。');return}
   if(f.type!=='application/pdf'&&!n.endsWith('.pdf')){toast('不支援的格式，請改存成 PDF 或圖片再上傳。');return}
   const mb=f.size/(1024*1024);
   if(mb>curLimits[1]){setModal('pricing');toast('檔案超過目前方案的 '+curLimits[1]+'MB 上限');return}
   if(!free&&!sb&&effectivePlanIdx===0&&quotaS<=0)return noQuota();
   toast('正在讀取 PDF…');
   try{const lib=await loadPdf();lib.GlobalWorkerOptions.workerSrc=PDFJS+'pdf.worker.min.js';
    const doc=await lib.getDocument({data:await f.arrayBuffer()}).promise;const total=doc.numPages,out=[];if(total>curLimits[0]){setModal('pricing');toast('此檔案共 '+total+' 頁，超過目前方案的 '+curLimits[0]+' 頁上限');return}
    for(let p=1;p<=total;p++){const pg=await doc.getPage(p);const tc=await pg.getTextContent();
     let cells=null;try{cells=await renderCells(pg,gridRef.current)}catch(x){cells=null}
     const ss=cleanText(tc.items);
     const b=ss.length?ss.map(s=>[s,'']):[['(No extractable text on this page.)','此頁沒有可擷取的文字，請改以圖片上傳。']];
     pushCells(out,cells,p,total,mk('Page '+p+' / '+total,'第 '+p+' / '+total+' 頁',b,null,''),ss.join('\n'))}
    use(out.length?out:[mk('Blank','空白',[['(No content detected.)','']])],free);lastFile.current=f;toast('已讀取 PDF：共 '+total+' 頁')
   }catch(err){toast('PDF 解析套件無法載入或檔案無法讀取，請改存成圖片後上傳。')}};

  const nav='bg-white border border-[#E2DCCD] hover:bg-[#EFEBE1] text-[#1F3A5F]';
  const planBadgeText=authSnap.usage
    ?(authSnap.usage.plan==='pro'?'💎 '+(authSnap.usage.plan_name||'易讀通行證 Pro'):authSnap.usage.plan==='basic'?'👑 '+(authSnap.usage.plan_name||'易讀通行證'):(authSnap.usage.plan_name||'免費體驗版'))
    :['訪客','👑 易讀通行證','💎 易讀通行證 Pro'][effectivePlanIdx];

  return html`<div class="h-full flex flex-col">
  <header class="relative pr-16 flex flex-wrap items-center gap-2 px-4 py-2 bg-[#FBF9F4] border-b border-[#E2DCCD]">
   <div class="font-extrabold text-lg mr-2" style=${{color:NAVY}}>📖 易讀 <span style=${{color:SAGE}}>EasyRead</span></div>
   <span class="text-xs px-2 py-1 rounded-full bg-[#E8EFEA]" style=${{color:NAVY}}>剩餘 ${!sb&&effectivePlanIdx>0?'∞':remainingPages} 頁</span>
   ${authSnap.usage?html`<button onClick=${()=>setModal('pricing')} class="text-xs px-2 py-1 rounded-full bg-amber-50 border border-amber-200 text-[#1F3A5F]" title="加購或活動點數">💎 ${authSnap.usage.extra_points||0} 點</button>`:null}
   <select value=${mode} onChange=${e=>{const v=e.target.value;setMode(v);gridRef.current=v==='single'?'single':'auto';if(lastFile.current)pickDoc({target:{files:[lastFile.current],value:''}},true)}} class="text-sm px-2 py-1.5 rounded-lg border border-[#E2DCCD] bg-white text-[#1F3A5F]" title="講義排版"><option value="single">單格（單張完整）</option><option value="auto">多格（自動拆分）</option></select>
   <label class="px-3 py-1.5 rounded-lg text-sm font-medium text-white cursor-pointer focus-within:ring-2 ring-[#7C9A8A]" style=${{background:NAVY}}>⬆ 上傳簡報 (PDF / PPTX)<input type="file" accept=".pdf,.pptx,.ppt,application/pdf" class="sr-only" onChange=${pickDoc}/></label>
   <label class=${'px-3 py-1.5 rounded-lg text-sm font-medium cursor-pointer focus-within:ring-2 ring-[#7C9A8A] '+nav}>🖼 上傳圖片<input type="file" accept="image/*" class="sr-only" onChange=${pickImg}/></label>
   <${Btn} c=${nav} onClick=${()=>setSwap(!swap)}>⇄ 左右互換<//>
   <label class="flex items-center gap-1.5 text-sm cursor-pointer select-none"><input type="checkbox" checked=${sync} onChange=${()=>setSync(!sync)}/>同步捲動</label>
   <div class="flex-1"></div>
   <${Btn} c=${PB[effectivePlanIdx]} onClick=${()=>setModal('pricing')}>${planBadgeText}<//>
   <${Btn} c=${nav} onClick=${()=>effectivePlanIdx>0?setNoteOpen(!noteOpen):setModal('pricing')}>🧮 計算紙<//>
   <${Btn} c=${ann.on?'bg-[#1F3A5F] text-white':nav} onClick=${()=>effectivePlanIdx>0?setAnn(a=>({...a,on:!a.on})):setModal('pricing')}>🖊 標註<//>
   <${Btn} c=${nav} onClick=${()=>setOpen(!open)}>${open?'收合':'展開'} AI 面板<//>
   <div class="absolute top-2 right-3 z-50"><button onClick=${()=>setMenu(!menu)} aria-label="選單" class=${'w-10 h-10 rounded-xl text-xl '+nav}>${menu?'✕':'☰'}</button>${menu&&html`<div class="fixed inset-0 z-40" onClick=${()=>setMenu(false)}></div><div class="absolute right-0 top-12 z-50 w-72 rounded-2xl bg-white shadow-2xl border border-[#E2DCCD] p-2 text-[#1F3A5F]">${[
     ['📖','易讀導覽',()=>setModal('guide')],
     ['★','收藏名詞（'+fav.size+'）',()=>setModal('fav')],
     ['📝','整份講義重點與試題（10/30題）',()=>setModal('docExam')],
     ['📤','匯出雙語筆記',()=>effectivePlanIdx>0?setModal('export'):setModal('pricing')],
     ['📁','我的資料夾',()=>{
       if(sb&&!user){setModal('auth');toast('請先登入再開啟我的資料夾');return}
       if(sb&&!authSnap.canFolders){setModal('pricing');toast('目前方案未開放資料夾功能，請升級 Pro');return}
       if(!sb&&effectivePlanIdx<2){setModal('pricing');toast('「我的資料夾」為易讀 Pro 專屬');return}
       setModal('folders');
     }],
     ['💎','方案與定價',()=>setModal('pricing')],
     ['💡','問題回報 / 功能許願',()=>setModal('feedback')],
     [user?'👤':'🔑',user?(user.email||'帳號資訊'):'註冊 / 登入',()=>setModal('auth')]
   ].map(([ic,l,f])=>html`<button key=${l} onClick=${()=>{setMenu(false);f()}} class="w-full text-left px-4 py-3 rounded-xl hover:bg-[#E8EFEA] truncate">${ic} ${l}</button>`)}</div>`}</div>
  </header>
  ${prog.total>0&&html`<div class="flex items-center gap-3 px-4 py-1.5 text-xs bg-[#F1F5F2] border-b border-[#E2DCCD] text-[#1F3A5F]"><span>翻譯進度 ${prog.done}/${prog.total}${prog.busy?'（進行中 '+prog.busy+'）':''}${prog.err?'・失敗 '+prog.err:''}</span><div class="flex-1 h-1.5 rounded-full bg-[#DDE6E0] overflow-hidden"><div class="h-full bg-[#7C9A8A]" style=${{width:(prog.done/prog.total*100)+'%'}}></div></div>${prog.err?html`<button class="underline" onClick=${tr.retryAll}>重試失敗的頁面</button>`:null}</div>`}
  ${notice&&html`<div class="flex flex-wrap items-center gap-2 px-4 py-2 text-sm bg-amber-50 border-b border-amber-200 text-amber-900"><span class="flex-1">⚠ ${notice}</span><button onClick=${()=>setNotice(null)} class="text-xl text-amber-700 px-1">×</button></div>`}
  <div class="flex-1 flex min-h-0">
   <div ref=${box} class="flex-1 flex min-w-0">
    <div style=${{width:split+'%'}} class="min-w-0"><${Pane} lang=${lang[0]} hl=${hl} setHl=${setHl} refEl=${A} onScroll=${scroll(A,B)} cw=${cw} an=${an} tr=${tr}/></div>
    <div onPointerDown=${()=>drag.current=true} class="w-1.5 cursor-col-resize bg-[#D8D2C2] hover:bg-[#7C9A8A] touch-none" title="拖曳調整寬度"></div>
    <div class="flex-1 min-w-0"><${Pane} lang=${lang[1]} hl=${hl} setHl=${setHl} refEl=${B} onScroll=${scroll(B,A)} cw=${cw} an=${an} tr=${tr}/></div>
   </div>
   ${open&&html`<aside class="w-72 sm:w-80 border-l border-[#E2DCCD] shrink-0 flex flex-col"><div class="flex-1 min-h-0"><${Assistant} cur=${cur} tab=${tab} setTab=${setTab} fav=${fav} setFav=${setFav} plan=${effectivePlanIdx} onUp=${()=>setModal('pricing')} ver=${ver} toast=${toast}/></div><${AskAI} cur=${cur}/></aside>`}
  </div>
  ${modal==='guide'&&html`<${Modal} title="易讀導覽" onClose=${()=>setModal(null)}>
   <ol class="space-y-3 text-sm">${['上傳簡報（PDF / PPTX）或課堂圖片。','左右雙欄自動對照，滑鼠移到句子即可看到對應翻譯亮起。','用「左右互換」切換閱讀習慣，拖曳中線調整寬度。','右側 AI 面板整理本頁重點、必考名詞與模擬考題。'].map((t,i)=>html`<li key=${i} class="flex gap-3"><span class="w-6 h-6 rounded-full text-white text-center shrink-0" style=${{background:SAGE}}>${i+1}</span>${t}</li>`)}</ol>
   <div class="flex gap-2 mt-5"><${Btn} c="text-white" style=${{background:NAVY}} onClick=${()=>setModal(null)}>開始體驗<//>${!user&&html`<${Btn} c=${nav} onClick=${()=>setModal('auth')}>註冊 / 登入<//>`}</div><//>`}
  ${modal==='fav'&&html`<${FavModal} fav=${fav} setFav=${setFav} toast=${toast} onClose=${()=>setModal(null)}/>`}
  ${modal==='docExam'&&html`<${DocExamModal} onClose=${()=>setModal(null)} toast=${toast}/>`}
  ${modal==='pasteOne'&&html`<${Modal} title=${'貼上本頁原文（第 '+(pi+1)+' 張）'} onClose=${()=>setModal(null)} w="max-w-xl"><p class="text-sm text-gray-600 mb-2">圖片文字無法自動辨識時，把這一頁的英文貼在這裡，一鍵生成中文譯文。</p><textarea value=${paste1} onChange=${e=>setPaste1(e.target.value)} placeholder="貼上這一張投影片的英文原文…" class="w-full h-48 p-3 rounded-lg border border-[#E2DCCD] bg-white text-sm"></textarea><${Btn} c="text-white mt-3" style=${{background:NAVY}} onClick=${()=>{const t=paste1.trim();if(t.length<3){toast('請先貼上這一頁的英文原文');return}const s=SLIDES[pi];if(!s)return;s.paste=t;s.b=(t.match(/[^\n.!?]+[.!?]*/g)||[t]).map(x=>[x.trim(),'']).filter(x=>x[0]);resetDocSummary();setModal(null);tr.run(pi)}}>✨ 一鍵生成中文譯文<//><//>`}
  ${crop&&html`<${CropModal} key=${crop.kind+(crop.i==null?crop.url:crop.i)} src=${crop.kind==='new'?crop.url:(SLIDES[crop.i]&&SLIDES[crop.i].img)} isNew=${crop.kind==='new'} onDone=${cropDone} onSkip=${()=>crop.kind==='new'?cropDone(null):setCrop(null)}/>`}
  ${modal==='export'&&html`<${Modal} title="匯出雙語筆記" onClose=${()=>setModal(null)} w="max-w-md"><div class="space-y-2 text-sm"><p class="text-gray-600">檔案包含原簡報縮圖、標註筆跡與中文翻譯。</p><${Btn} c="w-full text-white" style=${{background:NAVY}} onClick=${()=>doExport('html')}>⬇ 下載雙語筆記（.html）<//><${Btn} c=${'w-full '+nav} onClick=${()=>doExport('md')}>⬇ 下載純文字版（.md）<//><${Btn} c=${'w-full '+nav} onClick=${()=>doExport('print')}>🖨 列印 / 另存為 PDF<//></div><//>`}
  ${modal==='folders'&&html`<${Modal} title="📁 我的資料夾" onClose=${()=>setModal(null)} w="max-w-xl"><div class="space-y-4 text-sm">
  <div class="p-3 rounded-xl bg-white border border-[#E2DCCD] space-y-2"><div class="font-semibold text-[#1F3A5F]">儲存目前講義（已翻譯 ${prog.done} 張）</div><div class="flex gap-2"><select value=${fSel||(lib[0]&&lib[0].id)||''} onChange=${e=>setFSel(e.target.value)} class="border border-[#E2DCCD] rounded-lg px-2 py-1.5 bg-white">${lib.map(f=>html`<option key=${f.id} value=${f.id}>${f.name}</option>`)}</select><input value=${sName} onChange=${e=>setSName(e.target.value)} placeholder="講義名稱（例：第三章 酸鹼）" class="flex-1 min-w-0 border border-[#E2DCCD] rounded-lg px-2 py-1.5"/><${Btn} c="text-white" style=${{background:NAVY}} onClick=${saveDeck}>儲存<//></div></div>
  <div class="flex gap-2"><input value=${fName} onChange=${e=>setFName(e.target.value)} placeholder="新增科目資料夾（例：普通化學、微積分）" class="flex-1 min-w-0 border border-[#E2DCCD] rounded-lg px-2 py-1.5 bg-white"/><${Btn} c=${nav} onClick=${addFolder}>＋ 新增<//></div>
  ${lib.length?lib.map(f=>html`<div key=${f.id} class="rounded-xl border border-[#E2DCCD] bg-white p-3"><div class="flex items-center gap-2">${ren==='f:'+f.id?html`<input value=${renV} onChange=${e=>setRenV(e.target.value)} class="flex-1 min-w-0 border border-[#E2DCCD] rounded-lg px-2 py-1"/><button class="px-2 text-[#1F3A5F]" onClick=${doRen}>確定</button>`:html`<b class="flex-1 text-[#1F3A5F]">📁 ${f.name} <span class="font-normal text-gray-500">（${f.items.length}）</span></b><button title="重新命名" onClick=${()=>{setRen('f:'+f.id);setRenV(f.name)}}>✎</button><button class="text-red-700" onClick=${()=>doDel('f:'+f.id)}>${del==='f:'+f.id?'確定刪除？':'🗑'}</button>`}</div>
   ${f.items.map(x=>html`<div key=${x.id} class="flex items-center gap-2 mt-2 pl-3">${ren==='i:'+f.id+':'+x.id?html`<input value=${renV} onChange=${e=>setRenV(e.target.value)} class="flex-1 min-w-0 border border-[#E2DCCD] rounded-lg px-2 py-1"/><button class="px-2 text-[#1F3A5F]" onClick=${doRen}>確定</button>`:html`<span class="flex-1 min-w-0">📄 ${x.name} <span class="text-xs text-gray-500">${new Date(x.ts).toLocaleDateString('zh-TW')}・${x.slides.length} 張</span></span><button class="text-[#1F3A5F] underline" onClick=${()=>openItem(x)}>開啟</button><button title="重新命名" onClick=${()=>{setRen('i:'+f.id+':'+x.id);setRenV(x.name)}}>✎</button><button class="text-red-700" onClick=${()=>doDel('i:'+f.id+':'+x.id)}>${del==='i:'+f.id+':'+x.id?'確定刪除？':'🗑'}</button>`}</div>`)}</div>`):html`<div class="text-gray-500">還沒有資料夾，先建立一個科目（如：普通化學、微積分）。</div>`}</div><//>`}
  ${modal==='feedback'&&html`<${Modal} title="問題回報 / 功能許願" onClose=${()=>setModal(null)} w="max-w-md"><textarea class="w-full h-32 p-3 rounded-lg border border-[#E2DCCD] bg-white text-sm" placeholder="遇到什麼問題，或想要什麼功能？"></textarea><${Btn} c="text-white mt-3" style=${{background:NAVY}} onClick=${()=>{setModal(null);toast('已收到你的回饋，謝謝！')}}>送出<//><//>`}
  ${modal==='auth'&&html`<${AuthModal} onClose=${()=>setModal(null)} toast=${toast} authSnap=${authSnap} onAuthReq=${n=>setLocalUser({email:n})} />`}
  ${ann.on&&html`<div class="fixed bottom-4 left-1/2 -translate-x-1/2 z-[45] flex flex-wrap justify-center max-w-[96vw] items-center gap-1.5 rounded-2xl bg-white shadow-xl border border-[#E2DCCD] px-3 py-2 text-sm text-[#1F3A5F]"><span class="font-medium">🖊 標註</span><button onClick=${()=>setAnn(a=>({...a,allowTouch:!a.allowTouch}))} class=${'px-2.5 py-1 rounded-full text-xs '+(ann.allowTouch?'bg-amber-100 text-amber-900':'bg-[#E8EFEA] text-[#1F3A5F]')}>${ann.allowTouch?'✋ 手指畫寫：開':'✏ 限 Apple Pencil'}</button>${[['pen','筆'],['hi','螢光'],['eraser','橡皮擦']].map(([k,l])=>html`<button key=${k} onClick=${()=>setAnn(a=>({...a,tool:k}))} class=${'px-2.5 py-1 rounded-full '+(ann.tool===k?'bg-[#1F3A5F] text-white':'bg-[#EFEBE1]')}>${l}</button>`)}${['#E53935','#1E66F5','#2E9E5B','#F2B600'].map(c=>html`<button key=${c} onClick=${()=>setAnn(a=>({...a,col:c,tool:a.tool==='eraser'?'pen':a.tool}))} class=${'w-6 h-6 rounded-full border-2 '+(ann.col===c?'border-black':'border-white')} style=${{background:c}}></button>`)}<button onClick=${undo} class="px-2.5 py-1 rounded-full bg-[#EFEBE1]">↩ 上一步</button><button onClick=${()=>{stk.c=stk.c.filter(e=>e.k!==String(cur)&&e.k!=='z'+cur);setAnnInk(o=>({...o,[cur]:null,['z'+cur]:null}))}} class="px-2.5 py-1 rounded-full bg-[#EFEBE1]">清除本頁</button><button onClick=${()=>setAnn(a=>({...a,on:false}))} class="px-2.5 py-1 rounded-full text-white bg-[#7C9A8A]">完成</button></div>`}
  ${noteOpen&&html`<${Notes} cur=${cur} ink=${ink} setInk=${setInk} allowTouch=${ann.allowTouch} setAllowTouch=${v=>setAnn(a=>({...a,allowTouch:v}))} onClose=${()=>setNoteOpen(false)}/>`}
  ${modal==='pricing'&&html`<${Pricing2} onClose=${()=>setModal(null)} toast=${toast} plan=${effectivePlanIdx} setPlan=${setPlan} authSnap=${authSnap} onOpenAuth=${()=>setModal('auth')} canSwitchAdmin=${canSwitchAdmin}/>`}
  ${msg&&html`<div class="fixed bottom-6 left-1/2 -translate-x-1/2 z-[60] px-4 py-2 rounded-full text-white text-sm shadow-lg" style=${{background:NAVY}}>${msg}</div>`}
  </div>`}

class EB extends React.Component{constructor(p){super(p);this.state={e:null}}static getDerivedStateFromError(e){return{e:e}}componentDidCatch(e,i){try{window.__showErr&&window.__showErr('畫面渲染錯誤：'+(e&&e.message)+'\n'+String(i&&i.componentStack||'').slice(0,500))}catch(_){}}render(){return this.state.e?React.createElement('div',{style:{padding:24,font:'15px/1.7 sans-serif',color:'#991B1B'}},'畫面發生錯誤：'+(this.state.e.message||this.state.e),React.createElement('div',null,React.createElement('button',{onClick:function(){location.reload()},style:{marginTop:12,padding:'6px 14px'}},'重新整理'))):this.props.children}}
ReactDOM.createRoot(document.getElementById('root')).render(html`<${EB}><${App}/><//>`);
</script>
</body>
</html>
