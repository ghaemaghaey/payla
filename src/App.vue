<script setup></script>

<template>
  <div class="flex flex-col w-full min-h-screen max-w-md mx-auto h-[30%]">
    <div class="items-center flex-col flex bg-purple justify-center">
      <div class="font-anjoman-bold text-white py-20 font-black text-4xl">ورود به پایلا</div>
    </div>
    <div class="bg-white p-10 h-[80vh] rounded-t-4xl items-end flex flex-col">
      <p class="font-anjoman-medium mb-2 mt-13 text-lg">لطفا شماره همراه خود را وارد کنید</p>
      <div dir="rtl" class="flex flex-row items-center bg-gray-100 w-full rounded-lg p-2">
        <img src="/src/icons/Vector (Stroke).svg" class="w-6 h-6" alt="" />
        <input
          class="focus:outline-none bg-gray-100 px-2 rounded-lg h-full py-3 w-full"
          type="number"
          placeholder="مثلا ۰۹۱۲۳۴۵۶۷۸۹"
        />
      </div>
      <button
        class="w-full filter disabled:opacity-45 bg-brightpurple mt-5 py-4 flex flex-row items-center justify-center rounded-2xl"
        dir="rtl"
        disabled
      >
        <p class="text-white font-anjoman mx-2">ادامه</p>
        <img src="/src/icons/arrow.svg" class="h-6 w-6" alt="" />
      </button>
      <div class="w-full justify-center items-center flex mt-10">
        <div class="flex flex-row mt-2 items-center justify-center">
          <p class="font-anjoman-medium text-sm">نیاز به کمک دارم</p>
          <div class="bg-gray-200 p-2 mx-1 rounded-full">
            <img src="/src/icons/headphone.svg" class="h-6 w-6" alt="" />
          </div>
        </div>
      </div>
      <div
        class="flex flex-col items-center w-full absolute bottom-5 right-0 justify-center"
        dir="rtl"
      >
        <p class="font-anjoman text-sm">
          با ورود به سیستم،با <span class="text-orange-500">شرایط،ضوابط</span> ما موافقت می کنید.
        </p>
      </div>
    </div>
  </div>
</template>
