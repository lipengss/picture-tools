<template>
  <div>
    <!-- Bootstrap导航栏 -->
    <nav class="navbar navbar-expand-lg navbar-light bg-light">
      <div class="container-fluid">
         <Badge color="secondary">
   New
  </Badge>
        <NuxtLink class="navbar-brand" to="/">图片工具</NuxtLink>
        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
          <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarNav">
          <ul class="navbar-nav">
            <li class="nav-item">
              <NuxtLink class="nav-link" to="/" active-class="active">首页</NuxtLink>
            </li>
            <li class="nav-item">
              <NuxtLink class="nav-link" to="/process" active-class="active">图片处理</NuxtLink>
            </li>
            <li class="nav-item">
              <NuxtLink class="nav-link" to="/convert" active-class="active">图片转换</NuxtLink>
            </li>
            <li class="nav-item">
              <NuxtLink class="nav-link" to="/about" active-class="active">关于</NuxtLink>
            </li>
          </ul>
        </div>
      </div>
    </nav>
    <!-- 页面内容插槽 -->
    <div class="container mt-4">
      <slot />
    </div>
  </div>
</template>