<template>
<div class="container "><!--text-center=Yazıyı ortalar (sadece metin!). justify-content-center=Flexbox içindeki çocuk elemanları yatayda ortalar.-->
  <div class="col-row text-centerjustify-content-center "><!--Margin = Dış boşluk.Kutunun dışındaki boşluktur.Yani kutu ile başka bir kutu arasındaki mesafe. -->
      <nav class="navbar navbar-expand-lg bg-body-tertiary">
  <div class="container-fluid">
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse justify-content-around" id="navbarNav">
      <ul class="navbar-nav">
        <li class="nav-item mx-3">
          <a class="nav-link" aria-current="page" href="#about_mine">Home <!--active koyarsak o koyu olur-->
          </a>
        </li>
        <li class="nav-item">
          <a class="nav-link" href="#mal">Hakkımda</a>
        </li>
        <li class="nav-item mx-3">
          <a class="nav-link" href="#project">Projeler</a>
        </li>
         <li class="nav-item">
          <a class="nav-link" href="#communication">İletişim</a>
        </li>
        <li class="nav-item mx-3">
          <a class="nav-link disabled" aria-disabled="true">Disabled</a>
        </li>
      </ul>
    </div>
  </div>
</nav>
    
  </div>
 </div>
</template>

<script setup>

</script>