[index.html](https://github.com/user-attachments/files/36739849/index.html)
# last-train<!doctype html>
<html lang="zh-CN">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<style>body{margin:0}</style>
<title>末班列车</title>
<meta name="claude:search" content="中文剧情解谜小游戏。恐怖风格，配有插图和可开关的音效。深夜在末班地铁上醒来，探索车厢、收集物品、做出选择，走向五个不同结局。文字冒险，多结局互动故事。">
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@400;700&family=Noto+Sans+SC:wght@400;500&display=swap">
<style>
/* 布局：车窗 + LED 报站屏在上，故事与选项单列在下 */
:root{color-scheme:dark;--bg:#0d1b1e;--panel:#152a2d;--line:#2d4a4c;--fg:#e6ece8;--dim:#8ba5a2;--led:#ffb23e;--red:#e0655c;
--story:"Noto Serif SC","Songti SC",serif;--ui:"Noto Sans SC","PingFang SC",sans-serif}
body{background:var(--bg);color:var(--fg);font-family:var(--ui);padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px))}
main{max-width:36em;margin:0 auto;padding-block:20px 40px;display:flex;flex-direction:column;gap:16px}
header{display:flex;justify-content:space-between;align-items:baseline;gap:12px}
h1{font:700 24px var(--story);margin:0;letter-spacing:.2em}
.count{color:var(--dim);font-size:13px}
.window{position:relative;height:110px;border:8px solid var(--panel);border-radius:28px;background:#060d10;overflow:hidden}
.window i{position:absolute;height:3px;border-radius:2px;background:var(--led);opacity:.55;animation:pass linear infinite}
@keyframes pass{from{left:110%}to{left:-30%}}
.stopped .window i{animation-play-state:paused}
.board{background:#05090a;color:var(--led);border-radius:6px;padding:8px 14px;font:500 14px ui-monospace,Menlo,monospace;letter-spacing:.12em;display:flex;justify-content:space-between;gap:12px}
#text{font:400 17px/2 var(--story);min-height:8em}
#text p{margin:0 0 .8em;animation:in .5s both}
@keyframes in{from{opacity:.15;transform:translateY(4px)}}
#note{color:var(--led);font-size:14px}
#choices{display:flex;flex-direction:column;gap:10px}
button{font:400 15px/1.6 var(--ui);color:var(--fg);background:var(--panel);border:1px solid var(--line);border-radius:6px;padding:12px 16px;text-align:left;cursor:pointer}
button:hover{border-color:var(--led)}
button:focus-visible{outline:2px solid var(--led);outline-offset:2px}
.bag{border-top:1px dashed var(--line);padding-top:12px;font-size:13px;color:var(--dim);display:flex;flex-wrap:wrap;gap:8px}
.bag span.item{border:1px solid var(--line);border-radius:99px;padding:1px 10px;color:var(--fg)}
.ending{font:700 20px var(--story);color:var(--red);letter-spacing:.1em}
@media (prefers-reduced-motion:reduce){.window i,#text p{animation:none}}

:root{--bg:#070909;--panel:#121617;--line:#2b3233;--fg:#d9dcd6;--dim:#7d8886;--led:#ff4b3e;--red:#e5483d}
.art{border:1px solid var(--line);border-radius:10px;overflow:hidden;background:#030505}
.art svg{display:block;width:100%;height:auto}
.fl{animation:fl 6s steps(1) infinite}
@keyframes fl{0%,100%{opacity:1}41%{opacity:.25}44%{opacity:1}47%{opacity:.5}50%{opacity:1}}
.ghost{opacity:0;animation:gh 9s ease-in-out infinite}
@keyframes gh{0%,55%,100%{opacity:0}68%,76%{opacity:.75}}
.sway{animation:sw 3.5s ease-in-out infinite alternate;transform-box:fill-box;transform-origin:50% 0}
@keyframes sw{from{transform:rotate(-7deg)}to{transform:rotate(7deg)}}
#snd{font-size:13px;padding:4px 10px}
@media (prefers-reduced-motion:reduce){.fl,.ghost,.sway{animation:none}.ghost{opacity:.4}}
button{min-height:48px;touch-action:manipulation;-webkit-tap-highlight-color:transparent}
button:active{border-color:var(--led);transform:scale(.99)}
#snd{min-height:40px;white-space:nowrap}
header{align-items:center}
@media (max-width:480px){main{padding-block:12px 28px;gap:12px}h1{font-size:20px;letter-spacing:.1em;white-space:nowrap}.count{font-size:12px;white-space:nowrap}.art{margin-inline:-6px}#text{font-size:16px;line-height:1.9;min-height:0}}
@media (hover:none){button:hover{border-color:var(--line)}button:active{border-color:var(--led)}}
</style>
<main>
<header><h1>末班列车</h1><span class="count" id="count"></span><button id="snd" aria-pressed="false">声音：关</button></header>
<div class="art" id="art"></div>
<div class="board"><span id="place"></span><span class="fl">00:00</span></div>
<div id="text" aria-live="polite"></div>
<div id="note"></div>
<div id="choices"></div>
<div class="bag" id="bag"></div>
</main>
<script>
const S={
start:{a:"car",p:"7 号车厢",t:["你是被一滴水惊醒的。它落在后颈上，冰得像一根手指。","手机停在 00:00。线路图上的站名全被指甲刮掉了。","整节车厢空着，可每个座位都还留着一个潮湿的人形印子。","口袋里多了一张车票，「目的地」是空白的。纸还是温的。"],give:"空白车票",c:[["起身看看周围","seven"],["这一定是梦，闭上眼继续睡","sleep"]]},
seven:{a:"car",p:"7 号车厢",t:["车厢尽头坐着一个看报的老人。他很久没有翻页了。","连接门上用红漆写着：「失物招领请往前走。不要回头数座位。」","红色的紧急拉手在你头顶轻轻晃动，像刚被谁碰过。"],c:[["和老人说话","old"],["走进 6 号车厢","six"],["拉下紧急拉手","brake"]]},
old:{a:"old",p:"7 号车厢",t:["报纸后面传来声音：「这趟车，只载弄丢了东西的人。」嗓音不是从头的位置发出来的。","报纸的日期是二十年前的今天。头版是一张末班车的照片，车窗里有个人，穿着你今天的衣服。","「想下车，就想起你丢了什么，再写上目的地。」一支铅笔从报纸下面递出来。那只手有六根手指。"],give:"铅笔",c:[["接过铅笔，快步往前走","six"],["退回座位旁","seven"]]},
six:{a:"girl",p:"6 号车厢",t:["一个系红围巾的小女孩背对你跪在座位上，在起雾的车窗上画房子。","玻璃里映出你，也映出她。倒影里的她一直面朝着你，没有眨眼。","她画的房子门口有一棵歪脖子树。你的胃猛地缩紧了。","「我的本子不见了，」她没有回头，「找不到的话，你替我留下来，好不好？」"],c:[["答应帮她找本子","five"],["问她要去哪里","ask"],["退回 7 号车厢","seven"]]},
ask:{a:"girl",p:"6 号车厢",t:["「去夏天呀。」她的头慢慢转过来，身子却一动没动。","「那里永远不天黑。下一站就是。你陪我吗？」"],c:[["握住她冰凉的手","summer"],["强作镇定，先帮她找本子","five"]]},
five:{a:"lost",p:"5 号车厢 · 失物招领",t:["行李架上塞满了东西：单只的童鞋、缠着头发的梳子、还在震动的手机。","震动的那部屏幕亮着，来电显示是你自己的号码。","角落的蓝色铁皮柜上着三位密码锁。纸条写着：「密码是你离开那个家时的门牌号。」柜子里有东西在轻轻敲门。"],c:[["翻一翻那些旧物","stuff"],["靠近铁皮柜开锁","lock"],["去车头的驾驶室","cab"],["回 6 号车厢","six"]]},
stuff:{a:"photo",p:"5 号车厢 · 失物招领",t:["一张受潮的照片：歪脖子树下，系红围巾的孩子笑得缺了门牙。那是你。","孩子身后的窗户里，站着一个高高的黑影。你确定小时候看这张照片时，它还在屋里更深的地方。","门牌写着「槐花巷 27」。背面是你稚嫩的字：「207 是隔壁王奶奶家，别走错。」"],give:"旧照片",c:[["攥紧照片，回到铁皮柜前","five"]]},
lock:{a:"lock",p:"5 号车厢 · 失物招领",t:["锁上有三个转轮。门牌号不足三位时，前面补零。","柜里的敲击声停了。它在等你。"],c:[["拨到 207","wrong"],["拨到 027","open"],["拨到 720","wrong"],["缩回手","five"]]},
wrong:{a:"wrong",p:"5 号车厢 · 失物招领",t:["灯灭了一秒。再亮起时，柜缝里多了几根手指，又缓缓缩了回去。","密码不对。也许该先找找有关那个家的线索。"],c:[["再试一次","lock"],["去翻翻旧物","stuff"]]},
open:{a:"book",p:"5 号车厢 · 失物招领",t:["咔哒。柜子里空无一人，只有一本贴满星星的本子，封面写着你的名字。","前几页是蜡笔画的房子。后面每一页画的都是这节车厢，最后一页画着正在看本子的你，身后站着列车员。","第一页有一行字：「长大以后，我要画很多房子，让每个人都找得到家。」","你想起来了。你丢掉的，是那个喜欢画画的自己。"],give:"星星本子",c:[["别回头，把本子还给小女孩","give"],["回头，去车头的驾驶室","cab"]]},
cab:{a:"cab",p:"车头",t:["驾驶室没有司机。前方也没有轨道，只有一片往后退的黑。","列车员缓缓转身。帽檐下面是一张光滑的、什么都没有的脸。","「我值班太久了。」声音来自你背后。他把帽子递过来：「你也没地方可去吧？」"],c:[["接过帽子","conductor"],["后退，逃回车厢","five"]]},
give:{a:"girl",p:"6 号车厢",t:["小女孩抱住本子。倒影里那张脸终于眨了眨眼，露出缺了门牙的笑。","「送给你啦。快写，它们要过来了。」身后的车厢，灯正一节一节熄灭。","广播里挤满了重叠的声音：「请持票乘客填写目的地。」"],c:[["用铅笔写下「家」","home",["铅笔"]],["慌乱中写下「公司」","sleep"],["抓住小女孩的手，一起逃","summer"],["手边没有笔，回去找","old"]]},
sleep:{a:"seat",end:"结局 · 准点到站",p:"终点站",t:["工作人员把你摇醒。原来是梦。","走出车站时，你发现自己怎么也想不起童年的任何一件事。","而你后颈上的水，一直没有干。"]},
brake:{a:"platform",end:"结局 · 无名站台",p:"？？站",t:["车门开了，你跳上站台。列车开走时，每一扇车窗里都有人看着你。","站台没有出口。广播每隔一分钟报一次时：00:00。","长椅上有一个潮湿的人形印子，大小和你刚好一样。"]},
summer:{a:"summer",end:"结局 · 永远的夏天",p:"夏天站",t:["蝉声震天，太阳停在正中央，一动不动。","小女孩拉着你跑向歪脖子树。你低头，发现自己的手变得很小。","树下站着一个穿着你衣服的大人。它朝你挥挥手，上了车。"]},
conductor:{a:"conductor",end:"结局 · 新任列车员",p:"车头",t:["帽子扣上的一瞬间，你摸到自己的脸：光滑，平整，什么都没有。","原来的列车员有了五官，是你的。他下了车，没有回头。","下一位乘客在 7 号车厢睡着了。该去查票了。"]},
home:{a:"home",end:"真结局 · 下一站，家",p:"槐花巷站",t:["最后一笔落下，熄灭的灯全部亮起。门外的黑影停在一步之遥，慢慢退了回去。","天刚蒙蒙亮，歪脖子树还在。你拨通了很久没打的电话：「我回来看看。」","翻开本子，最后一页变了：列车开远，只剩一个红围巾的孩子在窗口朝你挥手。"]}
};
const KEY="last-train-endings",TOTAL=Object.values(S).filter(s=>s.end).length;
let found=[];try{const v=JSON.parse(localStorage.getItem(KEY));if(Array.isArray(v))found=v}catch(e){}
let bag=[];
const $=id=>document.getElementById(id);
const R=(x,y,w,h,f,e="")=>`<rect x="${x}" y="${y}" width="${w}" height="${h}" fill="${f}" ${e}/>`;
const C=(x,y,r,f,e="")=>`<circle cx="${x}" cy="${y}" r="${r}" fill="${f}" ${e}/>`;
const P=(d,f,e="")=>`<path d="${d}" fill="${f}" ${e}/>`;
const L=(d,c,w=2,e="")=>P(d,"none",`stroke="${c}" stroke-width="${w}" stroke-linecap="round" ${e}`);
const eyes=(x,y,g=7,c="#ff4b3e")=>C(x-g/2,y,1.6,c)+C(x+g/2,y,1.6,c);
const txt=(x,y,s,c,n=12,e="")=>`<text x="${x}" y="${y}" fill="${c}" font-size="${n}" text-anchor="middle" font-family="serif" ${e}>${s}</text>`;
const shade=(x,y,k=1)=>`<g transform="translate(${x} ${y}) scale(${k})">`+C(0,0,10,"#000")+P("M-8 8Q-18 40-15 82H15Q18 40 8 8Z","#000")+eyes(0,-1,8,"#e8eee8")+`</g>`;
const tree=(x,c)=>L(`M${x} 176C${x-4} 140 ${x+10} 125 ${x} 100M${x+2} 128Q${x+30} 118 ${x+36} 92M${x} 112Q${x-26} 104 ${x-30} 80M${x} 101Q${x+8} 82 ${x-2} 66`,c,6);
const inside=(extra)=>R(0,0,360,200,"#0b1212")+P("M0 0L130 60V140L0 200Z","#111c1b")+P("M360 0L230 60V140L360 200Z","#111c1b")+P("M0 200L130 140H230L360 200Z","#080b0b")+R(130,60,100,80,"#0e1716")+R(158,74,44,66,"#030505",'stroke="#2b3a38"')+
 P("M14 46L60 67V122L14 138Z","#020404")+P("M76 74L112 90V118L76 124Z","#020404")+P("M346 46L300 67V122L346 138Z","#020404")+P("M284 74L248 90V118L284 124Z","#020404")+
 `<g class="fl">`+P("M140 0H220L190 54H170Z","#cfe8d8",'opacity=".12"')+R(165,52,30,4,"#cfe8d8")+`</g>`+
 L("M70 20L150 62M290 20L210 62","#3b4a48",2)+[[92,32],[268,32],[120,47]].map(([x,y])=>`<g class="sway">`+L(`M${x} ${y}v22`,"#56635f",2)+C(x,y+28,6,"none",'stroke="#8f2a24" stroke-width="2"')+`</g>`).join("")+extra;
const A={
car:()=>inside(`<g class="ghost">`+shade(180,92,.6)+`</g>`+[40,292].map(x=>P(`M${x} 176q8-30 16 0q10 6 2 14h-20q-8-8 2-14Z`,"#2a4a4c",'opacity=".45"')).join("")),
old:()=>inside(P("M128 196Q132 120 180 112Q228 120 232 196Z","#050707")+C(180,96,18,"#050707")+P("M132 108L180 118L228 108V166L180 178L132 166Z","#b9b29a")+L("M180 118V178","#6d6756")+R(142,122,28,20,"#3a362c")+eyes(156,131,6,"#e8eee8")+L("M142 150h30M142 157h28M189 124h30M189 132h28M189 140h30M189 148h24","#6d6756")+[0,1,2,3,4,5].map(i=>L(`M${228} ${146+i*5}q14 ${-2} ${22-Math.abs(i-2)*2} 3`,"#c9c4b4",3)).join("")),
girl:()=>R(0,0,360,200,"#0b1212")+R(50,14,260,142,"#0a1a20",'rx="18" stroke="#2b3a38" stroke-width="6"')+
 L("M84 106V70l28-22 28 22v36ZM104 106V86h16v20M160 106q-6-26 6-44m-2 18q16-6 16-22m-16 14q-14-4-16-18","#8fb4b8",2,'opacity=".7"')+
 `<g opacity=".55">`+P("M236 138Q240 96 258 96Q276 96 280 138Z","#6b2320")+C(258,78,18,"#b8c4c0")+P("M238 80Q240 54 258 56Q278 54 278 80Q268 66 258 68Q246 66 238 80Z","#111")+C(251,79,3,"#000")+C(266,79,3,"#000")+L("M250 90q8 4 16 0","#000",1.5)+`</g>`+
 R(30,162,300,38,"#1a2524")+C(178,100,23,"#080606")+P("M146 168Q150 122 178 120Q206 122 210 168Z","#100c0c")+P("M160 118q18 10 36 0l3 12q-20 9-42 0ZM194 126l12 36-13 3-8-35Z","#c0392f"),
lost:()=>R(0,0,360,200,"#0b1212")+L("M16 66H250M16 126H250","#3b4a48",5)+R(34,44,34,20,"#24302f")+P("M82 64v-12h14l8 6q10 0 10 6Z","#5a2b28")+R(128,30,22,36,"#05100f",'stroke="#8fb4b8" rx="3"')+`<g class="fl">`+R(131,35,16,24,"#9fd8c8")+`</g>`+C(186,52,11,"#4a4436")+L("M180 56q-16 14-10 30M190 56q10 18 2 36","#000",1.5)+R(30,96,46,28,"#2c2a22")+R(98,104,58,20,"#1c2b33")+P("M180 124l8-30h24l8 30Z","#322020")+
 R(264,28,74,156,"#1d3a5c",'rx="4"')+L("M301 32V180","#0c1a2a")+R(292,98,18,22,"#c9a54a",'rx="3"')+L("M295 98v-6a6 6 0 0 1 12 0v6","#c9a54a",3)+L("M272 40h20M272 48h20M310 40h20M310 48h20","#0c1a2a")+R(0,184,360,16,"#080b0b"),
photo:()=>R(0,0,360,200,"#141110")+`<g transform="rotate(-3 180 100)">`+R(70,10,220,180,"#cfc4a4")+R(82,22,196,138,"#6f6650")+R(170,56,92,104,"#4a4334")+R(196,72,44,40,"#1d1a14")+`<g class="ghost" style="animation-duration:7s">`+shade(218,86,.3)+`</g>`+tree(116,"#2c271d")+C(174,106,11,"#d8c9a8")+P("M162 160l4-40q8-6 16 0l4 40Z","#3b3529")+R(164,116,20,7,"#a8352b")+eyes(174,104,7,"#2c271d")+L("M168 110q6 5 12 0","#2c271d",1.5)+txt(180,178,"槐花巷 27","#4a4334",13)+`</g>`,
lock:()=>R(0,0,360,200,"#10253c")+R(60,34,240,132,"#1d3a5c",'rx="6"')+R(92,66,176,70,"#7d682c",'rx="8"')+[120,180,240].map(x=>R(x-22,76,44,50,"#0a0a08",'rx="4"')+txt(x,111,"?","#e8d79a",28)).join("")+txt(180,184,"咚。　咚。　咚。","#8fb4b8",13,'class="fl"'),
wrong:()=>R(0,0,360,200,"#050b12")+R(40,0,134,200,"#1d3a5c")+R(196,0,124,200,"#1d3a5c")+R(174,0,22,200,"#000")+eyes(185,62,9)+[88,104,120,136].map((y,i)=>L(`M185 ${y}Q170 ${y-6} ${150+i%2*8} ${y+4}`,"#b9c2bc",7)).join(""),
book:()=>R(0,0,360,200,"#0b1212")+P("M40 40Q110 24 180 44V176Q110 156 40 172Z","#d8cfb4")+P("M320 40Q250 24 180 44V176Q250 156 320 172Z","#cfc5a8")+L("M70 120V90l30-22 30 22v30ZM92 120v-18h16v18","#b0473a",3)+L("M62 140h90M62 150h60","#4f7390",2)+L("M206 70h88v70h-88Z","#3a362c",2)+C(232,110,8,"#3a362c")+L("M232 118v20","#3a362c",4)+P("M262 140V92q10-14 20 0v48Z","#000")+eyes(272,94,7)+[[60,52],[150,62],[300,58]].map(([x,y])=>txt(x,y,"★","#c9a54a",16)).join(""),
cab:()=>R(0,0,360,200,"#090d0e")+R(36,14,288,108,"#010202",'stroke="#2b3a38" stroke-width="5"')+L("M180 68L60 120M180 68L300 120M180 68L40 60M180 68L320 40","#1c2a2c",1)+P("M0 200L40 138H320L360 200Z","#141b1c")+[80,104,256,280].map(x=>C(x,160,5,"#8f2a24",'class="fl"')).join("")+P("M126 200Q130 116 180 108Q230 116 234 200Z","#05070a")+C(180,82,27,"#c9c7ba")+P("M148 70q4-34 32-34t32 34ZM144 68h72v9h-72Z","#0d1220")+C(180,54,4,"#c9a54a"),
seat:()=>inside(P("M150 186q10-70 30-70t30 70Z","#24474a",'opacity=".5"')+C(180,106,13,"#24474a",'opacity=".5"')+P("M180 30q5 8 0 11q-5-3 0-11Z","#8fd0d8")),
platform:()=>R(0,0,360,200,"#05080a")+R(0,146,360,54,"#141819")+L("M0 146H360","#c9a54a",3)+R(120,22,120,34,"#000",'stroke="#2b3a38"')+txt(180,45,"00:00","#ff4b3e",18,'class="fl"')+L("M60 160h80M68 160v26M132 160v26M60 142h80","#4a5654",5)+P("M88 160q2-30 14-30t14 30Z","#2a4a4c",'opacity=".55"')+[258,296,334].map(x=>R(x-14,70,28,44,"#0d1f22")+eyes(x,88,8,"#e8eee8")).join(""),
summer:()=>R(0,0,360,200,"#b98a3c")+C(180,44,30,"#f4e6b0")+R(0,160,360,40,"#3d4a24")+tree(84,"#2a1c10")+C(212,138,9,"#2a1c10")+P("M200 176l6-30h12l6 30Z","#2a1c10")+R(204,146,16,5,"#a8352b")+C(236,142,7,"#2a1c10")+P("M228 176l4-26h8l4 26Z","#2a1c10")+shade(316,112,.8),
conductor:()=>inside(C(180,88,30,"#c9c7ba")+P("M144 76q4-38 36-38t36 38ZM140 73h80v10h-80Z","#0d1220")+C(180,58,4,"#c9a54a")+P("M118 200q6-76 62-78t62 78Z","#05070a")),
home:()=>`<defs><linearGradient id="dawn" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#2b3f63"/><stop offset="1" stop-color="#e3a077"/></linearGradient></defs>`+R(0,0,360,200,"url(#dawn)")+R(0,172,360,28,"#241c1c")+P("M172 172V110l52-40 52 40v62Z","#2e2426")+R(190,124,24,22,"#ffd27a")+R(236,134,22,38,"#ffd27a")+tree(92,"#241c1c")+C(320,40,2,"#fff")+C(40,30,1.5,"#fff")
};
let ac=null,on=false,master=null,beat=null;
function tone(f,d,v,type="sine"){if(!on||!ac)return;const o=ac.createOscillator(),g=ac.createGain(),t=ac.currentTime;o.type=type;o.frequency.value=f;g.gain.setValueAtTime(v,t);g.gain.exponentialRampToValueAtTime(.001,t+d);o.connect(g).connect(master);o.start(t);o.stop(t+d)}
function sound(want){
  on=want;
  if(on&&!ac){const AC=window.AudioContext||window.webkitAudioContext;if(!AC){on=false;return}ac=new AC();master=ac.createGain();master.connect(ac.destination);
    [41,43.5].forEach(f=>{const o=ac.createOscillator(),g=ac.createGain();o.type="sawtooth";o.frequency.value=f;g.gain.value=.05;o.connect(g).connect(master);o.start()})}
  if(ac){if(on){ac.resume();master.gain.value=1;clearInterval(beat);beat=setInterval(()=>{tone(60,.18,.35);setTimeout(()=>tone(52,.22,.25),260)},1600)}else{master.gain.value=0;clearInterval(beat)}}
}

function go(id){
  const s=S[id];let note="";
  if(s.give&&!bag.includes(s.give)){bag.push(s.give);note="获得："+s.give}
  if(s.end){if(!found.includes(id)){found.push(id);try{localStorage.setItem(KEY,JSON.stringify(found))}catch(e){}}}
    $("place").textContent=s.p;
  $("art").innerHTML=`<svg viewBox="0 0 360 200" role="img" aria-label="${s.p}场景插图">${A[s.a]()}</svg>`;
  $("text").innerHTML=(s.end?'<p class="ending">'+s.end+'</p>':"")+s.t.map((x,i)=>'<p style="animation-delay:'+i*.25+'s">'+x+'</p>').join("");
  $("note").textContent=note;
  const box=$("choices");box.innerHTML="";
  const list=s.end?[["重新上车","start"]]:s.c;
  list.forEach(([label,to,need])=>{
    if(need&&!need.every(n=>bag.includes(n)))return;
    if(label.startsWith("手边没有笔")&&bag.includes("铅笔"))return;
    const b=document.createElement("button");b.textContent=label;
    b.onclick=()=>{if(s.end)bag=[];tone(to==="wrong"?110:180,.5,.2,"triangle");go(to);window.scrollTo({top:0})};
    box.appendChild(b);
  });
  $("count").textContent="结局 "+found.length+" / "+TOTAL;
  $("bag").innerHTML="<span>随身物品</span>"+(bag.map(x=>'<span class="item">'+x+'</span>').join("")||"<span>无</span>");
}
$("snd").onclick=e=>{sound(!on);e.target.textContent="声音："+(on?"开":"关");e.target.setAttribute("aria-pressed",on)};
go("start");
</script>

</html>
