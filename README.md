
	<script async="" src="https://events.framer.com/script?v=2" data-fid="56eb1a6b9c0edfab2fb7b5efe82f1791cebc1f146271d897f9a9d7fc66ccd404" data-no-nt=""></script>
	<!-- Start of bodyStart -->
    
    <!-- End of bodyStart -->
	<script data-relative-date-script="global">!function(){var c=new Map;function p(e,t,n){let r=[n,{numeric:t,style:e}],o=JSON.stringify(r),s=c.get(o);if(s)return s;let i=new Intl.RelativeTimeFormat(...r);return c.set(o,i),i}function D(e,t,n,a,r,o,s){let i=U(e,t,n),d=F(e,t,i),u=p(a,r,s).format(d,i);return o?R(u):u}function R(e){return e.charAt(0).toUpperCase()+e.slice(1)}function U(e,t,n){if(n!=="auto")return n;let a=T(e,t);if(Math.abs(a)<=7)return"day";let r=g(e,t);if(Math.abs(r)<=4)return"week";let o=v(e,t);return Math.abs(o)<=12?"month":"year"}var h=1e3,y=6e4,C=36e5,M=864e5,w=6048e5;function F(e,t,n){let a=e.getTime()-t.getTime();switch(n){case"second":return Math.trunc(a/h);case"minute":return Math.trunc(a/y);case"hour":return Math.trunc(a/C);case"day":return T(e,t);case"week":return g(e,t);case"month":return v(e,t);case"quarter":return _(e,t);case"year":return x(e,t)}let r=n}function l(e){let t=new Date(e);return t.setUTCHours(0,0,0,0),t}function T(e,t){let n=l(e).getTime(),a=l(t).getTime();return Math.round((n-a)/M)}function f(e){let t=new Date(e),n=t.getUTCDay(),a=(n<1?7:0)+n-1;return t.setUTCDate(t.getUTCDate()-a),t.setUTCHours(0,0,0,0),t}function g(e,t){let n=f(e).getTime(),a=f(t).getTime();return Math.round((n-a)/w)}function v(e,t){let n=e.getUTCFullYear()-t.getUTCFullYear(),a=e.getUTCMonth()-t.getUTCMonth();return n*12+a}function m(e){let t=e.getUTCMonth();return Math.trunc(t/3)}function _(e,t){let n=e.getUTCFullYear()-t.getUTCFullYear(),a=m(e)-m(t);return n*4+a}function x(e,t){return e.getUTCFullYear()-t.getUTCFullYear()}window.__framer_formatRelativeDate=D;
}()</script>
	<div id="main"><style data-framer-html-style="">html body { background: rgb(255, 255, 255); }</style><div data-framer-root="" class="framer-wSDIh framer-i9Kxa framer-uowov0" style="min-height: 100vh; width: auto;"><header class="framer-376fsw" data-framer-name="Navigation"><div class="framer-1mmtrar" data-framer-name="home"><div class="framer-j78k4v" data-framer-component-type="RichTextContainer" style="transform: none;"><p dir="auto" style="--font-selector: RlM7SmV0QnJhaW5zIE1vbm8tc2VtaWJvbGQ=; --framer-font-family: &quot;JetBrains Mono&quot;, &quot;JetBrains Mono Placeholder&quot;, sans-serif; --framer-font-size: 18px; --framer-font-weight: 600; --framer-text-color: var(--token-e27ec8d7-0a24-42ca-9cf5-e8b5eaf0f0d9, rgb(0, 0, 0));" class="framer-text"><a class="framer-text framer-styles-preset-1ked9qm" data-styles-preset="VPSAKxccK" href="https://genuine-look-596484.framer.app/" rel="noopener">THE COOKFOROL</a></p></div></div><div class="framer-k3wqbq hidden-xhelec" data-framer-name="carousel"><div class="framer-osu0v2-container"><div style="width: 100%; height: fit-content; background: none; color: rgb(17, 17, 17); overflow: hidden; display: inline-flex; align-items: center; font-family: &quot;JetBrains Mono&quot;, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; box-sizing: border-box; user-select: none; opacity: 1;"><style>
                @import url('https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;700&display=swap');

                * { box-sizing: border-box; }

                .alphabet-wrap {
                    width: 100%;
                    display: flex;
                    justify-content: center;
                    align-items: center;
                    padding: 0;
                    overflow: hidden;
                }

                .alphabet-viewport {
                    width: min(100%, calc((18px * 14) + ((14 - 1) * 40px)));
                    height: 43px;
                    overflow-x: auto;
                    overflow-y: hidden;
                    scrollbar-width: none;
                    -ms-overflow-style: none;
                    mask-image: linear-gradient(to right, transparent 0%, black 10%, black 90%, transparent 100%);
                    -webkit-mask-image: linear-gradient(to right, transparent 0%, black 10%, black 90%, transparent 100%);
                    overscroll-behavior: none;
                    white-space: nowrap;
                    cursor: default;
                    user-select: none;
                    touch-action: pan-x;
                }

                .alphabet-viewport::-webkit-scrollbar {
                    display: none;
                }

                .alphabet-track {
                    display: inline-flex;
                    align-items: center;
                    gap: 40px;
                    height: 100%;
                    padding: 0;
                    margin: 0;
                    list-style: none;
                    width: max-content;
                }

                .letter {
                    display: inline-block;
                    padding: 0;
                    margin: 0;
                    border: 0;
                    background: transparent;
                    color: rgb(17, 17, 17);
                    font-family: inherit;
                    font-size: 18px;
                    font-weight: 600;
                    line-height: 1;
                    letter-spacing: 0;
                    text-transform: uppercase;
                    text-decoration: none !important;
                    -webkit-text-decoration: none !important;
                    -webkit-user-drag: none;
                    user-drag: none;
                    cursor: default;
                    pointer-events: auto;
                    flex: 0 0 auto;
                    vertical-align: middle;
                }

                .letter:visited {
                    color: rgb(17, 17, 17);
                    text-decoration: none !important;
                }

                .spacer {
                    width: min(100%, calc((18px * 14) + ((14 - 1) * 40px)));
                    flex: 0 0 auto;
                    height: 1px;
                    opacity: 0;
                    pointer-events: none;
                    display: block;
                }
            </style><div class="alphabet-wrap"><div class="alphabet-viewport" aria-label="Infinite alphabet carousel" role="region"><div class="alphabet-track"><div class="spacer"></div><a class="letter" href="https://a.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">A</a><a class="letter" href="https://b.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">B</a><a class="letter" href="https://c.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">C</a><a class="letter" href="https://d.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">D</a><a class="letter" href="https://e.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">E</a><a class="letter" href="https://f.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">F</a><a class="letter" href="https://g.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">G</a><a class="letter" href="https://h.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">H</a><a class="letter" href="https://i.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">I</a><a class="letter" href="https://j.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">J</a><a class="letter" href="https://k.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">K</a><a class="letter" href="https://l.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">L</a><a class="letter" href="https://m.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">M</a><a class="letter" href="https://n.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">N</a><a class="letter" href="https://o.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">O</a><a class="letter" href="https://p.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">P</a><a class="letter" href="https://q.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">Q</a><a class="letter" href="https://r.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">R</a><a class="letter" href="https://s.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">S</a><a class="letter" href="https://t.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">T</a><a class="letter" href="https://u.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">U</a><a class="letter" href="https://v.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">V</a><a class="letter" href="https://w.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">W</a><a class="letter" href="https://x.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">X</a><a class="letter" href="https://y.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">Y</a><a class="letter" href="https://z.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">Z</a><a class="letter" href="https://a.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">A</a><a class="letter" href="https://b.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">B</a><a class="letter" href="https://c.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">C</a><a class="letter" href="https://d.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">D</a><a class="letter" href="https://e.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">E</a><a class="letter" href="https://f.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">F</a><a class="letter" href="https://g.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">G</a><a class="letter" href="https://h.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">H</a><a class="letter" href="https://i.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">I</a><a class="letter" href="https://j.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">J</a><a class="letter" href="https://k.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">K</a><a class="letter" href="https://l.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">L</a><a class="letter" href="https://m.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">M</a><a class="letter" href="https://n.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">N</a><a class="letter" href="https://o.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">O</a><a class="letter" href="https://p.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">P</a><a class="letter" href="https://q.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">Q</a><a class="letter" href="https://r.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">R</a><a class="letter" href="https://s.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">S</a><a class="letter" href="https://t.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">T</a><a class="letter" href="https://u.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">U</a><a class="letter" href="https://v.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">V</a><a class="letter" href="https://w.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">W</a><a class="letter" href="https://x.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">X</a><a class="letter" href="https://y.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">Y</a><a class="letter" href="https://z.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">Z</a><a class="letter" href="https://a.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">A</a><a class="letter" href="https://b.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">B</a><a class="letter" href="https://c.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">C</a><a class="letter" href="https://d.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">D</a><a class="letter" href="https://e.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">E</a><a class="letter" href="https://f.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">F</a><a class="letter" href="https://g.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">G</a><a class="letter" href="https://h.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">H</a><a class="letter" href="https://i.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">I</a><a class="letter" href="https://j.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">J</a><a class="letter" href="https://k.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">K</a><a class="letter" href="https://l.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">L</a><a class="letter" href="https://m.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">M</a><a class="letter" href="https://n.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">N</a><a class="letter" href="https://o.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">O</a><a class="letter" href="https://p.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">P</a><a class="letter" href="https://q.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">Q</a><a class="letter" href="https://r.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">R</a><a class="letter" href="https://s.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">S</a><a class="letter" href="https://t.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">T</a><a class="letter" href="https://u.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">U</a><a class="letter" href="https://v.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">V</a><a class="letter" href="https://w.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">W</a><a class="letter" href="https://x.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">X</a><a class="letter" href="https://y.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">Y</a><a class="letter" href="https://z.com" target="_self" draggable="false" style="color: rgb(17, 17, 17); text-decoration: none;">Z</a><div class="spacer"></div></div></div></div></div></div></div><div class="framer-ekvr8p" data-framer-name="cart"><div class="framer-165d8t4-container"><div style="height: 100%; display: flex; border-radius: 10px; cursor: inherit; overflow: hidden; width: 100%; pointer-events: auto; opacity: 1;"><button aria-label="Search Icon" style="width: 100%; height: 100%; display: flex; align-items: center; justify-content: center; background: none; cursor: inherit; color: inherit; border: medium; border-radius: 10px; padding: 0px;"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 256 256" width="24" height="24" style="color: rgb(51, 51, 51);"><path d="M232.49,215.51,185,168a92.12,92.12,0,1,0-17,17l47.53,47.54a12,12,0,0,0,17-17ZM44,112a68,68,0,1,1,68,68A68.07,68.07,0,0,1,44,112Z" fill="currentColor"></path></svg></button></div></div></div></header><div class="framer-ndwox4" data-framer-name="padding"><div class="framer-1uofwc"><div class="framer-hiwy5k-container" data-framer-name="ITEM" id="hiwy5k" name="ITEM"><div name="ITEM" class="framer-6XqXw framer-phtt4 framer-v-phtt4" data-framer-name="Variant 1" data-highlight="true" tabindex="0" style="height: 100%; width: 100%; opacity: 1;"><div class="framer-k82k5b" data-framer-name="imgCont" style="opacity: 1;"><div class="framer-19t5wfi" data-framer-name="img" style="opacity: 1;"><div style="position: absolute; border-radius: inherit; inset: 0px;" data-framer-background-image-wrapper="true"><img decoding="auto" width="1280" height="1280" sizes="167px" srcset="https://framerusercontent.com/images/ubg0wo2W0wQXtJow3e8ijgBTqUY.png?scale-down-to=512&amp;width=1280&amp;height=1280 512w,https://framerusercontent.com/images/ubg0wo2W0wQXtJow3e8ijgBTqUY.png?scale-down-to=1024&amp;width=1280&amp;height=1280 1024w,https://framerusercontent.com/images/ubg0wo2W0wQXtJow3e8ijgBTqUY.png?width=1280&amp;height=1280 1280w" src="https://framerusercontent.com/images/ubg0wo2W0wQXtJow3e8ijgBTqUY.png?width=1280&amp;height=1280" alt="" style="display: block; width: 100%; height: 100%; border-radius: inherit; object-position: center center; object-fit: contain;"></div></div></div><div class="framer-luiu20" data-framer-name="textCont" style="background-color: rgba(0, 0, 0, 0); opacity: 1;"><div class="framer-1b26m6o" data-framer-component-type="RichTextContainer" style="--framer-link-text-color: rgb(0, 153, 255); --framer-link-text-decoration: underline; transform: none; opacity: 1;"><div dir="auto" class="framer-text" style="--font-selector: RlM7SmV0QnJhaW5zIE1vbm8tc2VtaWJvbGQ=; --framer-font-family: &quot;JetBrains Mono&quot;, &quot;JetBrains Mono Placeholder&quot;, sans-serif; --framer-font-size: 12px; --framer-font-weight: 600; --framer-line-height: 130%; --framer-text-alignment: center;">BAGUETTE</div></div><div class="framer-myvt9d" data-framer-component-type="RichTextContainer" style="--extracted-tcooor: rgba(0, 0, 0, 0.49); --framer-link-text-color: rgb(0, 153, 255); --framer-link-text-decoration: underline; transform: none; opacity: 1;"><div dir="auto" class="framer-text" style="--font-selector: RlM7SmV0QnJhaW5zIE1vbm8tbWVkaXVt; --framer-font-family: &quot;JetBrains Mono&quot;, &quot;JetBrains Mono Placeholder&quot;, sans-serif; --framer-font-size: 14px; --framer-font-weight: 500; --framer-line-height: 100%; --framer-text-alignment: center; --framer-text-color: var(--extracted-tcooor, rgba(0, 0, 0, 0.49));"></div></div></div></div></div><div class="framer-1qw314g-container" data-framer-name="ITEM" id="1qw314g" name="ITEM"><div name="ITEM" class="framer-6XqXw framer-phtt4 framer-v-phtt4" data-framer-name="Variant 1" data-highlight="true" tabindex="0" style="height: 100%; width: 100%; opacity: 1;"><div class="framer-k82k5b" data-framer-name="imgCont" style="opacity: 1;"><div class="framer-19t5wfi" data-framer-name="img" style="opacity: 1;"><div style="position: absolute; border-radius: inherit; inset: 0px;" data-framer-background-image-wrapper="true"><img decoding="auto" width="1424" height="747" sizes="167px" srcset="https://framerusercontent.com/images/CXnWxjvImLEhtsjfbQQvDF9pzdM.png?scale-down-to=512&amp;width=1424&amp;height=747 512w,https://framerusercontent.com/images/CXnWxjvImLEhtsjfbQQvDF9pzdM.png?scale-down-to=1024&amp;width=1424&amp;height=747 1024w,https://framerusercontent.com/images/CXnWxjvImLEhtsjfbQQvDF9pzdM.png?width=1424&amp;height=747 1424w" src="https://framerusercontent.com/images/CXnWxjvImLEhtsjfbQQvDF9pzdM.png?width=1424&amp;height=747" alt="" style="display: block; width: 100%; height: 100%; border-radius: inherit; object-position: center center; object-fit: contain;"></div></div></div><div class="framer-luiu20" data-framer-name="textCont" style="background-color: rgba(0, 0, 0, 0); opacity: 1;"><div class="framer-1b26m6o" data-framer-component-type="RichTextContainer" style="--framer-link-text-color: rgb(0, 153, 255); --framer-link-text-decoration: underline; transform: none; opacity: 1;"><div dir="auto" class="framer-text" style="--font-selector: RlM7SmV0QnJhaW5zIE1vbm8tc2VtaWJvbGQ=; --framer-font-family: &quot;JetBrains Mono&quot;, &quot;JetBrains Mono Placeholder&quot;, sans-serif; --framer-font-size: 12px; --framer-font-weight: 600; --framer-line-height: 130%; --framer-text-alignment: center;">BAGUETTE</div></div><div class="framer-myvt9d" data-framer-component-type="RichTextContainer" style="--extracted-tcooor: rgba(0, 0, 0, 0.49); --framer-link-text-color: rgb(0, 153, 255); --framer-link-text-decoration: underline; transform: none; opacity: 1;"><div dir="auto" class="framer-text" style="--font-selector: RlM7SmV0QnJhaW5zIE1vbm8tbWVkaXVt; --framer-font-family: &quot;JetBrains Mono&quot;, &quot;JetBrains Mono Placeholder&quot;, sans-serif; --framer-font-size: 14px; --framer-font-weight: 500; --framer-line-height: 100%; --framer-text-alignment: center; --framer-text-color: var(--extracted-tcooor, rgba(0, 0, 0, 0.49));"></div></div></div></div></div><div class="framer-llb1y2-container" data-framer-name="ITEM" id="llb1y2" name="ITEM"><div name="ITEM" class="framer-6XqXw framer-phtt4 framer-v-phtt4" data-framer-name="Variant 1" data-highlight="true" tabindex="0" style="height: 100%; width: 100%; opacity: 1;"><div class="framer-k82k5b" data-framer-name="imgCont" style="opacity: 1;"><div class="framer-19t5wfi" data-framer-name="img" style="opacity: 1;"><div style="position: absolute; border-radius: inherit; inset: 0px;" data-framer-background-image-wrapper="true"><img decoding="auto" width="1408" height="768" sizes="167px" srcset="https://framerusercontent.com/images/Ulq26cCV1s9K55qEz4aVDHuHk.png?scale-down-to=512&amp;width=1408&amp;height=768 512w,https://framerusercontent.com/images/Ulq26cCV1s9K55qEz4aVDHuHk.png?scale-down-to=1024&amp;width=1408&amp;height=768 1024w,https://framerusercontent.com/images/Ulq26cCV1s9K55qEz4aVDHuHk.png?width=1408&amp;height=768 1408w" src="https://framerusercontent.com/images/Ulq26cCV1s9K55qEz4aVDHuHk.png?width=1408&amp;height=768" alt="" style="display: block; width: 100%; height: 100%; border-radius: inherit; object-position: center center; object-fit: contain;"></div></div></div><div class="framer-luiu20" data-framer-name="textCont" style="background-color: rgba(0, 0, 0, 0); opacity: 1;"><div class="framer-1b26m6o" data-framer-component-type="RichTextContainer" style="--framer-link-text-color: rgb(0, 153, 255); --framer-link-text-decoration: underline; transform: none; opacity: 1;"><div dir="auto" class="framer-text" style="--font-selector: RlM7SmV0QnJhaW5zIE1vbm8tc2VtaWJvbGQ=; --framer-font-family: &quot;JetBrains Mono&quot;, &quot;JetBrains Mono Placeholder&quot;, sans-serif; --framer-font-size: 12px; --framer-font-weight: 600; --framer-line-height: 130%; --framer-text-alignment: center;">BAGUETTE</div></div><div class="framer-myvt9d" data-framer-component-type="RichTextContainer" style="--extracted-tcooor: rgba(0, 0, 0, 0.49); --framer-link-text-color: rgb(0, 153, 255); --framer-link-text-decoration: underline; transform: none; opacity: 1;"><div dir="auto" class="framer-text" style="--font-selector: RlM7SmV0QnJhaW5zIE1vbm8tbWVkaXVt; --framer-font-family: &quot;JetBrains Mono&quot;, &quot;JetBrains Mono Placeholder&quot;, sans-serif; --framer-font-size: 14px; --framer-font-weight: 500; --framer-line-height: 100%; --framer-text-alignment: center; --framer-text-color: var(--extracted-tcooor, rgba(0, 0, 0, 0.49));"></div></div></div></div></div><div class="framer-1mwzmtf-container" data-framer-name="ITEM" id="1mwzmtf" name="ITEM"><div name="ITEM" class="framer-6XqXw framer-phtt4 framer-v-phtt4" data-framer-name="Variant 1" data-highlight="true" tabindex="0" style="height: 100%; width: 100%; opacity: 1;"><div class="framer-k82k5b" data-framer-name="imgCont" style="opacity: 1;"><div class="framer-19t5wfi" data-framer-name="img" style="opacity: 1;"><div style="position: absolute; border-radius: inherit; inset: 0px;" data-framer-background-image-wrapper="true"><img decoding="auto" width="1280" height="1280" sizes="167px" srcset="https://framerusercontent.com/images/ubg0wo2W0wQXtJow3e8ijgBTqUY.png?scale-down-to=512&amp;width=1280&amp;height=1280 512w,https://framerusercontent.com/images/ubg0wo2W0wQXtJow3e8ijgBTqUY.png?scale-down-to=1024&amp;width=1280&amp;height=1280 1024w,https://framerusercontent.com/images/ubg0wo2W0wQXtJow3e8ijgBTqUY.png?width=1280&amp;height=1280 1280w" src="https://framerusercontent.com/images/ubg0wo2W0wQXtJow3e8ijgBTqUY.png?width=1280&amp;height=1280" alt="" style="display: block; width: 100%; height: 100%; border-radius: inherit; object-position: center center; object-fit: contain;"></div></div></div><div class="framer-luiu20" data-framer-name="textCont" style="background-color: rgba(0, 0, 0, 0); opacity: 1;"><div class="framer-1b26m6o" data-framer-component-type="RichTextContainer" style="--framer-link-text-color: rgb(0, 153, 255); --framer-link-text-decoration: underline; transform: none; opacity: 1;"><div dir="auto" class="framer-text" style="--font-selector: RlM7SmV0QnJhaW5zIE1vbm8tc2VtaWJvbGQ=; --framer-font-family: &quot;JetBrains Mono&quot;, &quot;JetBrains Mono Placeholder&quot;, sans-serif; --framer-font-size: 12px; --framer-font-weight: 600; --framer-line-height: 130%; --framer-text-alignment: center;">BAGUETTE</div></div><div class="framer-myvt9d" data-framer-component-type="RichTextContainer" style="--extracted-tcooor: rgba(0, 0, 0, 0.49); --framer-link-text-color: rgb(0, 153, 255); --framer-link-text-decoration: underline; transform: none; opacity: 1;"><div dir="auto" class="framer-text" style="--font-selector: RlM7SmV0QnJhaW5zIE1vbm8tbWVkaXVt; --framer-font-family: &quot;JetBrains Mono&quot;, &quot;JetBrains Mono Placeholder&quot;, sans-serif; --framer-font-size: 14px; --framer-font-weight: 500; --framer-line-height: 100%; --framer-text-alignment: center; --framer-text-color: var(--extracted-tcooor, rgba(0, 0, 0, 0.49));"></div></div></div></div></div><div class="framer-1ipbz6o-container" data-framer-name="ITEM" id="1ipbz6o" name="ITEM"><div name="ITEM" class="framer-6XqXw framer-phtt4 framer-v-phtt4" data-framer-name="Variant 1" data-highlight="true" tabindex="0" style="height: 100%; width: 100%; opacity: 1;"><div class="framer-k82k5b" data-framer-name="imgCont" style="opacity: 1;"><div class="framer-19t5wfi" data-framer-name="img" style="opacity: 1;"><div style="position: absolute; border-radius: inherit; inset: 0px;" data-framer-background-image-wrapper="true"><img decoding="auto" width="1280" height="1280" sizes="167px" srcset="https://framerusercontent.com/images/ubg0wo2W0wQXtJow3e8ijgBTqUY.png?scale-down-to=512&amp;width=1280&amp;height=1280 512w,https://framerusercontent.com/images/ubg0wo2W0wQXtJow3e8ijgBTqUY.png?scale-down-to=1024&amp;width=1280&amp;height=1280 1024w,https://framerusercontent.com/images/ubg0wo2W0wQXtJow3e8ijgBTqUY.png?width=1280&amp;height=1280 1280w" src="https://framerusercontent.com/images/ubg0wo2W0wQXtJow3e8ijgBTqUY.png?width=1280&amp;height=1280" alt="" style="display: block; width: 100%; height: 100%; border-radius: inherit; object-position: center center; object-fit: contain;"></div></div></div><div class="framer-luiu20" data-framer-name="textCont" style="background-color: rgba(0, 0, 0, 0); opacity: 1;"><div class="framer-1b26m6o" data-framer-component-type="RichTextContainer" style="--framer-link-text-color: rgb(0, 153, 255); --framer-link-text-decoration: underline; transform: none; opacity: 1;"><div dir="auto" class="framer-text" style="--font-selector: RlM7SmV0QnJhaW5zIE1vbm8tc2VtaWJvbGQ=; --framer-font-family: &quot;JetBrains Mono&quot;, &quot;JetBrains Mono Placeholder&quot;, sans-serif; --framer-font-size: 12px; --framer-font-weight: 600; --framer-line-height: 130%; --framer-text-alignment: center;">BAGUETTE</div></div><div class="framer-myvt9d" data-framer-component-type="RichTextContainer" style="--extracted-tcooor: rgba(0, 0, 0, 0.49); --framer-link-text-color: rgb(0, 153, 255); --framer-link-text-decoration: underline; transform: none; opacity: 1;"><div dir="auto" class="framer-text" style="--font-selector: RlM7SmV0QnJhaW5zIE1vbm8tbWVkaXVt; --framer-font-family: &quot;JetBrains Mono&quot;, &quot;JetBrains Mono Placeholder&quot;, sans-serif; --framer-font-size: 14px; --framer-font-weight: 500; --framer-line-height: 100%; --framer-text-alignment: center; --framer-text-color: var(--extracted-tcooor, rgba(0, 0, 0, 0.49));"></div></div></div></div></div></div></div></div><div id="overlay"></div></div>
	<script>!function(){var w="framer_variant";function u(a,r){let e=r.indexOf("#"),t=e===-1?r:r.substring(0,e),o=e===-1?"":r.substring(e),n=t.indexOf("?"),h=n===-1?t:t.substring(0,n),d=n===-1?"":t.substring(n),s=new URLSearchParams(d),m=new URLSearchParams(a);for(let[i,l]of m)s.has(i)||i!==w&&s.append(i,l);let c=s.toString();return c===""?t+o:h+"?"+c+o}var g='div#main a[href^="#"],div#main a[href^="/"],div#main a[href^="."]',f="div#main a[data-framer-preserve-params]",S=document.currentScript?.hasAttribute("data-preserve-internal-params");if(window.location.search&&!navigator.webdriver&&!/bot|-google|google-|yandex|ia_archiver|crawl|spider/iu.test(navigator.userAgent)){let a=document.querySelectorAll(S?`${g},${f}`:f);for(let r of a){let e=u(window.location.search,r.href);r.setAttribute("href",e)}}
}()</script>
	
	<div id="__framer-badge-container"><!--$--><!--$--><!--$--><a class="framer-6jWyo framer-n0ccwk framer-v-n0ccwk framer-bmpgw8 __framer-badge" data-framer-appear-id="n0ccwk" data-framer-name="Light" data-nosnippet="true" style="will-change: transform; pointer-events: auto; opacity: 1; transform: none;" href="https://www.framer.com" rel="noopener" title="Create a free website with Framer, the website builder loved by startups, designers and agencies."><div class="framer-13yxzio" data-framer-name="Backdrop" style="background-color: rgb(255, 255, 255); border-radius: 10px; box-shadow: rgba(0, 0, 0, 0.17) 0px 0.602187px 1.56569px -1.5px, rgba(0, 0, 0, 0.14) 0px 2.28853px 5.95019px -3px, rgba(0, 0, 0, 0.02) 0px 10px 26px -4.5px; opacity: 1;"></div><div class="framer-19yaanm" data-framer-name="Content" style="transform: translate(-50%, -50%); opacity: 1;"><div class="framer-1kflzx5" style="opacity: 1;"><div data-framer-name="Logo" class="framer-hcsc7 framer-e50co" style="--1bd4d3i: rgb(0, 0, 0); --otdjsv: rgb(0, 0, 0); transform: translateX(-50%); opacity: 1;"></div></div><!--$--><p style="position:absolute;transform:scale(0.001)">Create a free website with Framer, the website builder loved by startups, designers and agencies.</p><div data-framer-name="Text" class="framer-g7oZR framer-1um7t9d" style="--1bd4d3i: rgb(0, 0, 0); --otdjsv: rgb(0, 0, 0); opacity: 1;"></div><!--/$--></div><div class="framer-j4ugry" data-framer-name="Bottom" style="mask:linear-gradient(180deg, rgba(0,0,0,0) 65%, rgba(0,0,0,1) 100%) add;-webkit-mask:linear-gradient(180deg, rgba(0,0,0,0) 65%, rgba(0,0,0,1) 100%) add;border-bottom-left-radius:11px;border-bottom-right-radius:11px;border-top-left-radius:11px;border-top-right-radius:11px;box-shadow:inset 0px 0px 0px 1px rgb(0, 0, 0);opacity:0.06"></div><div class="framer-jnuwbw" data-framer-name="Border" style="border-bottom-left-radius:11px;border-bottom-right-radius:11px;border-top-left-radius:11px;border-top-right-radius:11px;box-shadow:inset 0px 0px 0px 1px rgb(0, 0, 0);opacity:0.04"></div></a><!--/$--><!--/$--><!--/$--></div>
	<script data-framer-appear-animation="no-preference"></script>
	<script>typeof document<"u"&&(window.process={...window.process,env:{...window.process?.env,NODE_ENV:"production"}});</script>
	<script type="module" async="" data-framer-bundle="main">
		import * as Framer from "framer";
import * as React from "react";
import { createPortal } from "react-dom";
import * as ReactDOM from "react-dom/client";

		const routes = {tYNTI6oM9: {elements: {}, page: Framer.lazy(() => import("https://framerusercontent.com/modules/1HtTodobUyf6THkq3IQd/eqZOwGQW5LXuCZsoW69P/tYNTI6oM9.js")), path: "/"}}

		const locales = [{code: "en-US", id: "default", name: "English", slug: "", textDirection: "ltr"}]
		const collectionUtils = {}
		const framerSiteId = "56eb1a6b9c0edfab2fb7b5efe82f1791cebc1f146271d897f9a9d7fc66ccd404"
		

		const isBrowser = typeof document !== "undefined"
		const isBot = isBrowser && /bot|-google|google-|yandex|ia_archiver|crawl|spider/iu.test(navigator.userAgent)

		export async function getPageRoot({ routeId, pathVariables, localeId, collectionItemId }) {
			const rootPreload = routes[routeId].page.preload()

			const content = React.createElement(
				Framer.PageRoot,
				{
					isWebsite: true,
					environment: "site",
					routeId,
					pathVariables,
					routes,
					collectionUtils,
					framerSiteId,
					notFoundPage: Framer.lazy(() => import("__framer-not-found-page")),
					isReducedMotion: undefined,
					localeId,
					locales,
					preserveQueryParams: undefined,
					siteCanonicalURL: "https://genuine-look-596484.framer.app",
					EditorBar: 
			typeof window !== "undefined" ? (() => {
				if (isBot) {
					console.log("[Framer On-Page Editing] Unavailable because navigator is bot")
					return
				}

				return Framer.lazy(async () => {
					const dependencies = {
						__version: 3,
						framer: {
							useCurrentRoute: Framer.useCurrentRoute,
							useLocaleInfo: Framer.useLocaleInfo,
							useRouter: Framer.useRouter,
						},
						react: {
							createElement: React.createElement,
							Fragment: React.Fragment,
							memo: React.memo,
							useCallback: React.useCallback,
							useEffect: React.useEffect,
							useRef: React.useRef,
							useState: React.useState,
							useLayoutEffect: React.useLayoutEffect,
						},
						"react-dom": { createPortal },
					}

					window.__framer_editorBarDependencies = dependencies

					const { createEditorBar } = await import("https://framer.com/edit/init.mjs")
					return {
						default: createEditorBar(),
					}
				})
			})() : undefined
		,
					adaptLayoutToTextDirection: true,
					
					loadSnippetsModule: new Framer.LazyValue(() => import("https://framerusercontent.com/modules/5A7uZGT7SOkm5Chzc6cN/iFVI9mudo331fJ22SxSr/snippets.js")),
					initialCollectionItemId: collectionItemId,
				}
			)

			const contentWithFeaturesContext = React.createElement(
				Framer.LibraryFeaturesProvider,
				{
					children: content,
					value: {autobahnNavigation: true, disableCustomCode: false, editorBarDisableFrameAncestorsSecurity: false, motionDivToDiv: false, onPageLocalizationSupport: true, onPageMoveTool: true, synchronousNavigationOnDesktop: false, yieldOnTap: false}
				}
			)

			const contentWithGracefullyDegradingErrorBoundary = React.createElement(Framer.GracefullyDegradingErrorBoundary, {
				children: contentWithFeaturesContext
			})

			
			const page = React.createElement(Framer.PageEffectsProvider, {
				children: contentWithGracefullyDegradingErrorBoundary,
				value: {routes: {}}
			})

			// We don't want the initial render to immediately have to suspend.
			await rootPreload
			return page
		}

		if (isBrowser) {
			window.__framer_importFromPackage = (packageAndFilename, exportIdentifier) => () => {
				return React.createElement(Framer.ErrorPlaceholder, { error: 'Package component not supported: "' + exportIdentifier + '" in "' + packageAndFilename + '"' })
			}

			
			window.__framer_events = window.__framer_events || []

			// Initialize lazy modules cache for hydration
			Framer.initLazyModulesCache()

			// Fallback support for stack gaps
			Framer.installFlexboxGapWorkaroundIfNeeded()

			const container = document.getElementById("main")
			// We know that #main is parsed before this script, so we don't need to wait for DOMContentLoaded or similar events.
			if ("framerHydrateV2" in container.dataset) main(true, container)
			else main(false, container)
		}

		function track() {
			if (!isBrowser) return
			window.__framer_events.push(arguments)
		}

		async function main(shouldHydrate, container) {
			function handleError(error, errorInfo, recoverable = true) {
				if (error.caught || window.__framer_hadFatalError) return // we already logged it

				const componentStack = errorInfo?.componentStack
				if (recoverable) {
					console.warn("Caught a recoverable error. The site is still functional, but might have some UI flickering or degraded page load performance. If you are the author of this website, update external components and check recently added custom code or code overrides to fix the following server/client mismatches:\n", error, componentStack)
					// we only want to collect 1%, because this can be quite noisy (floods the data pipeline)
					if (Math.random() > 0.01) return
				} else {
					console.error("Caught a fatal error. Please report the following to the Framer team via https://www.framer.com/contact/:\n", error, componentStack)
				}
				track(recoverable ? "published_site_load_recoverable_error" : "published_site_load_error", {
					message: String(error),
					componentStack, // componentStack is more useful
					stack: componentStack ? undefined : error instanceof Error && typeof error.stack === "string" ? error.stack : null,
				})
			}

			try {
				let routeId, localeId, pathVariables, breakpoints, routeData
				if (shouldHydrate) {
					routeData = JSON.parse(container.dataset["framerHydrateV2"])
					routeId = routeData.routeId
					localeId = routeData.localeId
					pathVariables = routeData.pathVariables
					breakpoints = routeData.breakpoints

					routeId = Framer.patchRoutesForABTesting(routes, routeId) // Prioritize optimized route id to avoid flickering in browsers not supporting the server-timing header (Safari older than 16.4)
				} else {
					Framer.patchRoutesForABTesting(routes, undefined) // This must happen before inferInitialRouteFromPath

					
					const serverRouteExperimentEnabled = true
					const serverRoute = serverRouteExperimentEnabled && performance.getEntriesByType("navigation")[0]?.serverTiming?.find(e => e.name === "route")?.description
					if (serverRoute) {
						const routeData = new URLSearchParams(serverRoute)
						routeId = routeData.get("id")
						localeId = routeData.get("locale")
						for (const [key, value] of routeData.entries()) {
							if (!key.startsWith("var.")) continue
							pathVariables ??= {}
							pathVariables[key.slice(4)] = value
						}
					}
					if (!routeId || !localeId) {
						const routeData = Framer.inferInitialRouteFromPath(routes, decodeURIComponent(location.pathname), true, locales)
						routeId = routeData.routeId
						localeId = routeData.localeId
						pathVariables = routeData.pathVariables
					}
					
				}

				const pagePromise = getPageRoot({
					routeId,
					localeId,
					pathVariables,
					collectionItemId: routeData?.collectionItemId,
				})

				
if (typeof window !== "undefined") {
	void (async () => {
		const route = routes[routeId]

		const defaultLocaleId = "default"
		const framerLocale = locales.find(({ id }) => !localeId ? id === defaultLocaleId : id === localeId).code

		let collectionItemId = routeData?.collectionItemId ?? null
		if (collectionItemId === null && route?.collectionId && collectionUtils) {
			  const utils = await collectionUtils[route.collectionId]?.()
			  const [slug] = Object.values(pathVariables)
			  if (utils && typeof slug === "string") {
				  collectionItemId = (await utils.getRecordIdBySlug(slug, framerLocale || undefined)) ?? null
			  }
		}

		const resolvedDateTimeOptions = Intl.DateTimeFormat().resolvedOptions()
		const timezone = resolvedDateTimeOptions.timeZone
		const locale = resolvedDateTimeOptions.locale

		// wait for the page to be activated before sending the pageview event
		// https://developer.chrome.com/docs/web-platform/prerender-pages#impact-on-analytics
		await new Promise((resolve) => {
			if (document.prerendering) {
				document.addEventListener("prerenderingchange", resolve, { once: true })
			} else {
				resolve()
			}
		})

		window.__framer_events.push([
			"published_site_pageview",
			{
				framerSiteId: framerSiteId ?? null,
				version: 2,
				routePath: route?.path || "/",
				collectionItemId,
				framerLocale: framerLocale || null,
				webPageId: route?.abTestingVariantId ?? routeId,
				abTestId: route?.abTestId,
				referrer: document.referrer || null,
				url: window.location.href,
				hostname: window.location.hostname || null,
				pathname: window.location.pathname || null,
				hash: window.location.hash || null,
				search: window.location.search || null,
				timezone,
				locale,
			},
			"eager"
		])

		// Yield to avoid blocking the main thread with the user code
		await Framer.yieldToMain({ priority: "background", ensureContinueBeforeUnload: true, continueAfter: "paint" })

		document.dispatchEvent(new CustomEvent("framer:pageview", {
			detail: { framerLocale: framerLocale || null }
		}))
	})()
}


				const page = await pagePromise
				if (shouldHydrate) {
					

					Framer.withPerformanceMarks("framer-rewrite-breakpoints", () => {
						Framer.removeHiddenBreakpointLayersV2(breakpoints)
						window.__framer_onRewriteBreakpoints?.(breakpoints)
					})

					

					const startTransition = isBot ? cb => cb() : React.startTransition
					startTransition(() => {
						Framer.markHydrationStart()
						if (true) Framer.turnOffReactEventHandling()
						ReactDOM.hydrateRoot(container, page, { onRecoverableError: handleError })
					})
				} else {
					
					ReactDOM.createRoot(container, { onRecoverableError: handleError }).render(page)
				}
			} catch (error) {
				handleError(error, undefined, false)
				throw error
			}
		}

		

		
		;(function () {
			if (!isBrowser) return

			React.startTransition(() => {
				ReactDOM.hydrateRoot(
					document.getElementById("__framer-badge-container"),
					React.createElement(React.Suspense, {}, React.createElement(React.lazy(() => import("__framer-badge"))))
				)
			})
		})()
	</script>
	<!-- Start of bodyEnd -->
    
    <!-- End of bodyEnd -->


<div id="__framer-editorbar-container" dir="ltr" style="right: 10px; top: calc(-15px + 50vh); transform: translate(0px); transition: transform 100ms cubic-bezier(0.2, 0, 0, 1); cursor: pointer;"><span aria-label="Edit Framer Content" id="__framer-editorbar-label" style="right: 40px;">Edit Content</span><button type="button" aria-labelledby="__framer-editorbar-label" id="__framer-editorbar-button"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="none"><path d="M8.75 2.25a1.77 1.77 0 0 1 2.5 0h0c.69.69.69 1.81 0 2.5l-7 7h-2.5v-2.5Z" fill="transparent" stroke-width="1.5" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M8 11.75h3.75" fill="transparent" stroke-width="1.5" stroke="currentColor" stroke-linecap="round"></path></svg></button></div><iframe id="__framer-editorbar" src="https://framer.com/edit?framerSiteId=56eb1a6b9c0edfab2fb7b5efe82f1791cebc1f146271d897f9a9d7fc66ccd404&amp;source=genuine-look-596484.framer.app&amp;features=%7B%22editorBarDisableFrameAncestorsSecurity%22%3Afalse%2C%22onPageLocalizationSupport%22%3Atrue%2C%22onPageMoveTool%22%3Atrue%7D&amp;loadStart=1781710759424&amp;forceShow=true" aria-hidden="true" allow="autoplay" tabindex="-1" class="status_visually_hidden"></iframe>
