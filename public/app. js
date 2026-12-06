let me=null, currentBot=null, cachedBots=[];
async function api(url,opts={}) {
 const r=await fetch('/api'+url,{credentials:'same-origin',...opts,headers:{...(opts.body instanceof FormData?{}:{'Content-Type':'application/json'}),...(opts.headers||{})}});
 const data=await r.json().catch(()=>({}));
 if(!r.ok) throw new Error(data.error||'Request failed'); return data;
}
function msg(id,s){document.getElementById(id).textContent=s}
function openModal(id){document.getElementById(id).classList.add('show')}
function closeModal(id){document.getElementById(id).classList.remove('show')}
async function login(){try{me=await api('/login',{method:'POST',body:JSON.stringify({username:username.value,password:password.value})});await boot()}catch(e){msg('loginMsg',e.message)}}
async function logout(){await api('/logout',{method:'POST'});location.reload()}
async function boot(){document.getElementById('login').hidden=true;document.getElementById('app').hidden=false;document.querySelector('[data-tab="accounts"]').hidden=me.role!=='admin';await loadBots();if(me.role==='admin')await loadAccounts()}
async function init(){try{me=await api('/me');await boot()}catch{}}
function showTab(tab){document.querySelectorAll('.view').forEach(x=>x.hidden=x.id!==tab);document.querySelectorAll('.tab').forEach(x=>x.classList.toggle('active',x.dataset.tab===tab))}
async function loadBots(){cachedBots=await api('/bots');renderBots()}
function filterBots(){renderBots()}
function renderBots(){const term=(document.getElementById('botSearch')?.value||'').toLowerCase().trim();const bots=cachedBots.filter(b=>`${b.name} ${b.username||''} ${b.id}`.toLowerCase().includes(term));botList.innerHTML=bots.map(b=>`<article class="card"><h3>${esc(b.name)}</h3><p>${b.username?'Owner: '+esc(b.username)+' · ':''}Bot ID #${b.id}</p><span class="pill">${b.online?'ONLINE':'SAVED'}</span><div class="actions"><button onclick="connectBot(${b.id})">CONNECT</button><button class="ghost" onclick="openBot(${b.id},'${esc(b.name)}')">CONTROL</button><button class="danger" onclick="deleteBot(${b.id})">DELETE</button></div></article>`).join('')||'<p class="muted">No bots added yet.</p>'}
async function addBot(){try{await api('/bots',{method:'POST',body:JSON.stringify({name:botName.value,token:botToken.value})});botToken.value='';closeModal('botModal');await loadBots()}catch(e){msg('botMsg',e.message)}}
async function connectBot(id){try{const x=await api(`/bots/${id}/connect`,{method:'POST',body:'{}'});alert('Connected: '+x.tag);await loadBots()}catch(e){alert(e.message)}}
async function disconnectCurrentBot(){if(!currentBot)return;try{await api(`/bots/${currentBot}/disconnect`,{method:'POST',body:'{}'});msg('detailMsg','Bot disconnected.');await loadBots()}catch(e){msg('detailMsg',e.message)}}
async function musicAction(action){try{await api(`/bots/${currentBot}/music/${action}`,{method:'POST',body:'{}'});msg('detailMsg',`Music ${action} successful.`)}catch(e){msg('detailMsg',e.message)}}
async function deleteBot(id){if(!confirm('Delete this saved bot?'))return;try{await api(`/bots/${id}`,{method:'DELETE'});await loadBots()}catch(e){alert(e.message)}}
async function openBot(id,name){currentBot=id;botTitle.textContent=name;botDetail.hidden=false;document.getElementById('detailMsg').textContent='';try{await api(`/bots/${id}/connect`,{method:'POST',body:'{}'});const gs=await api(`/bots/${id}/guilds`);guildSelect.innerHTML=gs.map(g=>`<option value="${g.id}">${esc(g.name)}</option>`).join('');await loadChannels()}catch(e){msg('detailMsg',e.message)}}
async function loadChannels(){if(!currentBot||!guildSelect.value)return;try{const cs=await api(`/bots/${currentBot}/guilds/${guildSelect.value}/channels`);channelSelect.innerHTML=cs.map(c=>`<option value="${c.id}">${esc(c.name)}</option>`).join('')}catch(e){msg('detailMsg',e.message)}}
function closeDetail(){botDetail.hidden=true;currentBot=null}
async function voiceAction(action){try{await api(`/bots/${currentBot}/voice/${action}`,{method:'POST',body:JSON.stringify({guildId:guildSelect.value,channelId:channelSelect.value})});msg('detailMsg',action==='join'?'Joined voice channel.':'Left voice channel.')}catch(e){msg('detailMsg',e.message)}}
async function uploadMusic(){const f=audioFile.files[0];if(!f)return msg('detailMsg','Choose an audio file first.');const fd=new FormData();fd.append('audio',f);fd.append('guildId',guildSelect.value);fd.append('volume',volume.value);try{await api(`/bots/${currentBot}/music/upload`,{method:'POST',body:fd});msg('detailMsg','Playback started.')}catch(e){msg('detailMsg',e.message)}}
async function sendAnnouncement(){try{await api(`/bots/${currentBot}/announcement`,{method:'POST',body:JSON.stringify({guildId:guildSelect.value,channelId:channelSelect.value,message:announcement.value})});msg('detailMsg','Announcement sent.')}catch(e){msg('detailMsg',e.message)}}
async function loadAccounts(){const a=await api('/accounts');accountList.innerHTML=a.map(x=>`<article class="card"><h3>${esc(x.username)} <span class="pill">${x.role}</span></h3><p>${x.bot_count}/${x.bot_limit} bots · Announcement: ${x.announcement_enabled?'Allowed':'Off'} · ${x.held?'HELD':'ACTIVE'}</p><div class="actions"><button class="ghost" onclick="accountAction(${x.id},'${x.held?'unhold':'hold'}')">${x.held?'UNHOLD':'HOLD'}</button><button class="ghost" onclick="changeLimit(${x.id},${x.bot_limit})">BOT LIMIT</button><button class="ghost" onclick="toggleAnn(${x.id},${!x.announcement_enabled})">ANNOUNCEMENT</button><button class="ghost" onclick="resetAccountPassword(${x.id},'${esc(x.username)}')">RESET PASSWORD</button><button class="danger" onclick="accountAction(${x.id},'delete')">DELETE</button></div></article>`).join('')}
async function createAccount(){try{await api('/accounts',{method:'POST',body:JSON.stringify({username:newUsername.value,password:newPassword.value,role:newRole.value,botLimit:newLimit.value,announcementEnabled:newAnn.checked})});closeModal('accountModal');await loadAccounts()}catch(e){msg('accountMsg',e.message)}}
async function accountAction(id,action){if(action==='delete'&&!confirm('Permanently delete account and its saved bots?'))return;try{await api(`/accounts/${id}`,{method:'PATCH',body:JSON.stringify({action})});await loadAccounts()}catch(e){alert(e.message)}}
async function resetAccountPassword(id,name){const password=prompt(`Set a new password for ${name} (minimum 10 characters)`);if(password===null)return;try{await api(`/accounts/${id}/password`,{method:'PATCH',body:JSON.stringify({password})});alert('Password updated.')}catch(e){alert(e.message)}}
async function changeLimit(id,old){const n=prompt('New bot limit (0–100)',old);if(n===null)return;try{await api(`/accounts/${id}`,{method:'PATCH',body:JSON.stringify({action:'limit',botLimit:n})});await loadAccounts()}catch(e){alert(e.message)}}
async function toggleAnn(id,enabled){try{await api(`/accounts/${id}`,{method:'PATCH',body:JSON.stringify({action:'announcement',enabled})});await loadAccounts()}catch(e){alert(e.message)}}
function esc(s){return String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
init();
