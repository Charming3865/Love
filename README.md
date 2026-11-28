<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>PhoneLink — Consent-based screen sharing</title>
<script src="https://cdn.jsdelivr.net/npm/peerjs@1.5.4/dist/peerjs.min.js"></script>
<style>
*{box-sizing:border-box}body{margin:0;background:#f3f5f9;color:#152033;font:16px system-ui,Arial;padding:20px}
main{max-width:620px;margin:auto}h1{margin-bottom:4px}p{line-height:1.5;color:#46536a}
.card{background:white;padding:18px;border-radius:16px;margin:16px 0;box-shadow:0 3px 16px #0000000d}
button,input{font:inherit;padding:12px;border-radius:10px;border:1px solid #ccd3df;width:100%;margin:7px 0}
button{background:#235fe4;color:white;border:0;font-weight:600;cursor:pointer}button.secondary{background:#e9eef8;color:#20324d}button.danger{background:#a83232}
button:disabled{opacity:.6;cursor:not-allowed}video{width:100%;background:#111;border-radius:12px;min-height:160px;max-height:60vh}
.hidden{display:none}.code{font-size:1.3em;font-weight:700;word-break:break-word}.status{padding:10px;background:#eef3ff;border-radius:10px}.small{font-size:13px}
</style>
</head>
<body><main>
<h1>PhoneLink</h1><p>Consent-based phone screen sharing. No remote control.</p>
<div class="card"><div id="status" class="status" role="status" aria-live="polite">Ready. Choose Host or Viewer.</div></div>
<div class="card">
<h2>Host phone</h2>
<button id="hostBtn">Create a room</button>
<div id="hostPanel" class="hidden"><p>Share this room ID with the viewer:</p><div id="hostId" class="code"></div>
<button id="approveBtn" class="hidden">Approve viewer &amp; share my screen</button>
<button id="rejectBtn" class="secondary hidden">Reject viewer</button>
<button id="stopBtn" class="danger hidden">Stop screen sharing</button></div>
</div>
<div class="card">
<h2>Viewer phone</h2><label for="room">Enter the host's room ID</label>
<input id="room" placeholder="Room ID" autocomplete="off"><button id="joinBtn">Join room</button>
<div id="viewerPanel" class="hidden"><video id="remoteVideo" autoplay playsinline controls></video><button id="leaveBtn" class="secondary">Disconnect</button></div>
</div>
<div class="card small"><b>Important:</b> Use a trusted connection. The host must approve the request and choose what to share in the browser prompt. Screen-sharing support varies by browser and phone. This demo uses PeerJS's public signaling service; don't use it for confidential information.</div>
</main>
<script>
const $=id=>document.getElementById(id);
let peer=null,conn=null,call=null,stream=null,viewerId=null,role=null,requestPending=false;

function status(s){$("status").textContent=s}
function hideHostActions(){
  $("approveBtn").classList.add("hidden");$("rejectBtn").classList.add("hidden");
  $("approveBtn").disabled=false;requestPending=false;
}
function resetUI(){
  $("hostPanel").classList.add("hidden");$("hostId").textContent="";
  hideHostActions();$("stopBtn").classList.add("hidden");
  $("viewerPanel").classList.add("hidden");
  $("remoteVideo").srcObject=null;
}
function cleanup(){
  try{if(conn)conn.close()}catch{}
  try{if(call)call.close()}catch{}
  if(stream){stream.getTracks().forEach(t=>t.stop());stream=null}
  if(peer){try{peer.destroy()}catch{}peer=null}
  conn=null;call=null;viewerId=null;role=null;requestPending=false;
}
function startFresh(){
  cleanup();resetUI();
}
function showRequest(){
  if(role!=="host"||!conn||requestPending)return;
  requestPending=true;
  $("approveBtn").classList.remove("hidden");$("rejectBtn").classList.remove("hidden");
  status("Viewer is requesting access. Review before approving.");
}
function rejectRequest(){
  if(conn)try{conn.send({type:"reject"})}catch{}
  cleanup();resetUI();status("Request rejected.");
}
function stopSharing(){
  if(stream){stream.getTracks().forEach(t=>t.stop());stream=null}
  if(call){try{call.close()}catch{}call=null}
  if(conn){try{conn.send({type:"stopped"})}catch{}}
  $("stopBtn").classList.add("hidden");hideHostActions();
  status("Screen sharing stopped.");
}
$("hostBtn").onclick=()=>{
  startFresh();role="host";$("hostPanel").classList.remove("hidden");
  if(!window.Peer){status("PeerJS failed to load. Check your connection.");return}
  peer=new Peer();
  peer.on("open",id=>{$("hostId").textContent=id;status("Room created. Share the ID with the other phone.")});
  peer.on("connection",c=>{
    if(role!=="host"||conn){c.close();return}
    conn=c;viewerId=c.peer;
    c.on("data",m=>{
      if(!m||typeof m!=="object")return;
      if(m.type==="request")showRequest();
      if(m.type==="leave"){stopSharing();cleanup();resetUI();status("Viewer disconnected.")}
    });
    c.on("close",()=>{if(conn===c){stopSharing();conn=null;viewerId=null;hideHostActions();status("Viewer disconnected.")}});
    c.on("error",()=>status("Connection error with viewer."));
  });
  peer.on("error",e=>status("Connection error: "+(e&&e.type?e.type:"unknown")));
};
$("rejectBtn").onclick=rejectRequest;
$("approveBtn").onclick=async()=>{
  if(role!=="host"||!conn||!viewerId||!requestPending)return;
  $("approveBtn").disabled=true;status("Choose the screen/window to share in the browser prompt.");
  try{
    if(!navigator.mediaDevices||!navigator.mediaDevices.getDisplayMedia)throw new Error("unsupported");
    const selected=await navigator.mediaDevices.getDisplayMedia({video:true,audio:false});
    if(!conn||!peer){selected.getTracks().forEach(t=>t.stop());throw new Error("connection ended")}
    stream=selected;conn.send({type:"approved"});
    call=peer.call(viewerId,stream);
    if(!call)throw new Error("call failed");
    $("stopBtn").classList.remove("hidden");hideHostActions();
    stream.getVideoTracks()[0].addEventListener("ended",stopSharing,{once:true});
    status("Sharing your screen. Stop sharing at any time.");
  }catch(e){
    status("Screen sharing cancelled or unavailable.");
    if(conn)try{conn.send({type:"cancelled"})}catch{}
    if(stream){stream.getTracks().forEach(t=>t.stop());stream=null}
  }finally{$("approveBtn").disabled=false}
};
$("stopBtn").onclick=stopSharing;
$("joinBtn").onclick=()=>{
  startFresh();role="viewer";const hostId=$("room").value.trim();
  if(!hostId){status("Enter a room ID first.");return}
  if(!window.Peer){status("PeerJS failed to load. Check your connection.");return}
  $("viewerPanel").classList.remove("hidden");
  peer=new Peer();
  peer.on("open",viewerPeerId=>{
    conn=peer.connect(hostId);
    conn.on("open",()=>{conn.send({type:"request",viewerId:viewerPeerId});status("Request sent. Waiting for host approval.")});
    conn.on("data",m=>{
      if(!m||typeof m!=="object")return;
      if(m.type==="approved")status("Approved. Waiting for screen stream…");
      if(m.type==="reject")status("The host declined the request.");
      if(m.type==="cancelled")status("Screen sharing was cancelled.");
      if(m.type==="stopped")status("Host stopped sharing.");
    });
    conn.on("close",()=>{status("Connection closed.");$("remoteVideo").srcObject=null});
    conn.on("error",()=>status("Connection error. Check the room ID."));
  });
  peer.on("call",incoming=>{
    if(role!=="viewer"){incoming.close();return}
    call=incoming;
    incoming.on("stream",s=>{$("remoteVideo").srcObject=s;status("Receiving screen share.")});
    incoming.on("close",()=>{$("remoteVideo").srcObject=null;status("Screen stream ended.")});
    incoming.on("error",()=>status("Screen stream error."));
    incoming.answer();
  });
  peer.on("error",e=>status("Connection error: "+(e&&e.type?e.type:"unknown")+". Check the room ID and try again."));
};
$("leaveBtn").onclick=()=>{
  if(conn&&role==="viewer")try{conn.send({type:"leave"})}catch{}
  $("remoteVideo").srcObject=null;cleanup();resetUI();status("Disconnected.");
};
window.addEventListener("pagehide",cleanup);
</script></body></html>
