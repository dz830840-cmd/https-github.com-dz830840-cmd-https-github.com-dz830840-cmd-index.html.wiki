// script.js
let video = document.getElementById('video');
let canvas = document.getElementById('canvas');
let ctx = canvas.getContext('2d');
let photoPreview = document.getElementById('photoPreview');
let startCameraBtn = document.getElementById('startCamera');
let takePhotoBtn = document.getElementById('takePhoto');
let sendPhotoBtn = document.getElementById('sendPhoto');

startCameraBtn.addEventListener('click', startCamera);
takePhotoBtn.addEventListener('click', takePhoto);
sendPhotoBtn.addEventListener('click', sendPhoto);

function startCamera() {
  navigator.mediaDevices.getUserMedia({ video: true })
    .then(stream => {
      video.srcObject = stream;
      startCameraBtn.disabled = true;
      takePhotoBtn.disabled = false;
    })
    .catch(err => {
      console.error("Error accessing camera: ", err);
      alert("Could not access camera. Please check permissions.");
    });
}

function takePhoto() {
  ctx.drawImage(video, 0, 0, canvas.width, canvas.height);
  const dataUrl = canvas.toDataURL('image/png');
  
  // Display the photo
  photoPreview.innerHTML = `<img src="${dataUrl}" alt="Taken photo">`;
  takePhotoBtn.disabled = true;
  sendPhotoBtn.disabled = false;
}

function sendPhoto() {
  // In a real app, this would send the photo to a server
  alert("Photo would be sent to your friend (in a real implementation)");
  // Here you would typically:
  // 1. Upload the image data to your server
  // 2. Send a message to your friend
  // 3. Handle the server response
}
