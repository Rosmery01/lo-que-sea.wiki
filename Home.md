
<!DOCTYPE html>
<html>
<head>
	<meta name="auntor" content="Rosmery Rosario">
	<title>Tarea 5 de Rosmery</title>
	<meta charset='utf-8'>
    <link rel="stylesheet" href="estilo.css">
    <script type="text/javascript">
    // Guardar en el localStorage
  	var tblRecord = [];

    $(document).ready(function(){

    	createTableRow();


	$("#btnguardar").click(function(){
		var imgfoto = $("#imgfoto").val();
		var txtcedula = $("#txtcedula").val();
		var txtnombre = $("#txtnombre").val();
		var txtapellido = $("#txtapellido").val();
		var txttelefono =$("#txttelefono").val();

		/*var tblObj = {};
		tblObj.imgfoto = img;
		tblObj.txtcedula = txtcedula;
		tblObj.txtnombre = txtnombre;
		tblObj.txtapellido = txtapellido;
		tblObj.txttelefono = txttelefono;
		tblRecord.push(tblObj);*/
		var tblObj = {txtcedula: txtcedula, txtnombre: txtnombre, txtapellido: txtapellido, txttelefono: txttelefono}

		console.log(tblRecord);

		localStorage.tblData = JSON.stringify(tblRecord);
		createTableRow();
		$("#txtcedula").val("");
		$("#txtnombre").val("");
		$("#txtapellido").val("");
		$("#txttelefono").val("");
	});
});


    function crearTablaRow(){
    	tblRecord = JSON.parse(localStorage.tblData);

    	for(i=0; i<tblRecord.length; i++){
    		$("#tbody").empty();
    		var txtcedula = tblRecord[i].txtcedula;
    		var txtnombre = tblRecord[i].txtnombre;
    		var txtapellido = tblRecord[i].txtapellido;
    		var txttelefono = tblRecord[i].txttelefono;

    		var tblrow = "<tr><td>"+imgfoto+"</td><td>"
		       +txtcedula+"</td><td>"
		       +txtnombre+"</td><td>"
		       +txtapellido+"</td><td>"
		       +txttelefono+"</td></tr>";


	    $("#tbody").append(tblrow);

    	}
    }
//---------------------------------------------------------
    </script>
</head>
<script type="text/javascript">
window.addEventListener('load', init);

function init(){
	//Declaración de variables
	var video = document.querySelector('#video'),
	canvas = document.querySelector('#canvas'),
	btnfoto = document.querySelector('#btnfoto'),
	imgfoto = document.querySelector("#imgfoto");

	// función que nos permite acceder a la cámara
	navigator.getUserMedia = (
		navigator.getUserMedia|| //standard
		navigator.webkitGetUserMedia|| //chrome
		navigator.mozGetUserMedia|| //Morzilla
		navigator.msGetUserMedia //Internet Explorer
		);

	//Validación de que encontró el user media
	if (navigator.getUserMedia) {
		//Reproducir lo que vea la cámara en el vídeo
		navigator.getUserMedia({video:true},function(stream){
			video.src = window.URL.createObjectURL(stream);//lee la cámara
			video.play();//Reproduce el vídeo
		},function(e){console.log(e);})
	}
	else{
		alert('Tu navegador no es compatible con las opciones de video de HTML5.');
	}
	video.addEventListener('loadedmetadata',function(){canvas.width = videoWidth; canvas.height = video.videoHeight;}, false);
	btnfoto.addEventListener('click',function(){
		canvas.getContext('2d').drawImage(video,0,0);
		var imgData = canvas.toDataURL('image/jpeg');
		imgfoto.setAttribute('src',imgData);
	});
}</script>
<body>
	<div class="container">
			<h1> Datos de Personas;</h1>
			<br>
				             <div class="formbox"> 
					             <label for="txtcedula">Cédula: </label>
					             <input type="text" id="txtcedula"> 
				             </div>
				             <br>
				             <div class="formbox"> 
				                 <label for="txtnombre">Nombre: </label>
					             <input type="text" id="txtnombre"> 
				             </div>
				             <br>
				             <div class="formbox"> 
				                 <label for="txtapellido">Apellido: </label>
					             <input type="text" id="txtapellido"> 
				             </div>
				             <br>
				             <div class="formbox"> 
				 	             <label for="txttelefono">Teléfono: </label>
				            	 <input type="text" id="txttelefono"> 
				             </div>
				             <br>
				             <div class="formbox"> 
				   				 <button id="btnguardar">Guardar.</button>
				   			 </div>
				   		     <div class="formbox">
				   				 <video id="video" width="200" height="200" auntoplay="true"></video>
				   				 <canvas id="canvas" width="200" height="200"></canvas>
				   				 <img src="" id="imgfoto">
				   			 </div>
				   			 <div><button id="btnfoto">Tomar foto.</button></div>
			    	<table>
			    		<thead>
			    		<tr>
			    			<th>Foto:         </th>
			    			<th>Cédula:       </th>
			    			<th>Nommbre:      </th>
			    			<th>Apelldo:      </th>
			    			<th>Teléfono:     </th>
			    		</tr>
			    		</thead>
			    	    <tbody id="tbody">
			    	    	
			    	    </tbody>
			   	</table>     
</body>
</html>