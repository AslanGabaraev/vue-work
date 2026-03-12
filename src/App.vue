<script setup lang="ts">
    const goodsSection = document.querySelector(".goods__section");
    const PopupSection = document.querySelector(".hidden");
    function PopupToggle(){
        goodsSection?.classList.add("hidden");
        PopupSection?.classList.add("popup__section");
        
    }
</script>

<template>
    <header>
        <div>
            <img src="./assets/imgs/1221.webp" alt="tovar">
            <h2>Хороший товар</h2>
        </div>
        <div>
            <span>г.Владикавказ</span>
            <a @click="PopupToggle">Открыть попа</a>
        </div>
    </header>
    <section class="goods__section">
        <div class="goods">
            <img src="./assets/imgs/122.webp" alt="good">
            <span>Товар</span>
            <span>Хороший</span>
        </div>
        <div class="goods">
            <img src="./assets/imgs/1221.webp" alt="good">
            <span>Товар</span>
            <span>Хороший</span>
        </div>
        <div class="goods">
            <img src="./assets/imgs/212.webp" alt="good">
            <span>Товар</span>
            <span>Хороший</span>
        </div>
        <div class="goods">
            <img src="./assets/imgs/2121.webp" alt="godo">
            <span>Товар</span>
            <span>Хороший</span>
        </div>
    </section>
    <section class="popup__section">
        <div>
            <span>Popup alert</span>
            <span>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Quos vel ipsum,
                 id similique consequatur sapiente sit illo animi reprehenderit libero, rerum
                  aliquid corrupti a praesentium ipsa placeat qui nesciunt doloribus.</span>
        </div>
    </section>
</template>

<style>
    header
    {
        margin-top: 25px;
        display: flex;
        justify-content: space-around;
    }
    header div
    {
        display: flex;
        gap: 10px;
        align-items: center;
    }
    header img
    {
        width: 100px;
        height: 100px;
    }
    .goods__section
    {
        display: grid;
        grid-template-columns: repeat(4,1fr);
        padding: 100px;
        gap: 10px;
    }
    .goods
    {
        display: flex;
        flex-direction: column;
        gap: 12px;
        text-align: center;
        align-items: center;
    }
    .goods img
    {
        max-width: 300px;
        max-height: 300px;
    }
    .goods span
    {
        font-family: Verdana, Geneva, Tahoma, sans-serif;
        font-size: 24px;
        font-weight: 500;
    }
    .hidden{ display: none;}
    .popup__section
    {
        display: none;
        flex-direction: column;
        background-color: beige;
        border-radius: 12px;
        border: 1px solid seashell;
    }
    .popup__section div
    {
        display: flex;
        flex-direction: column;
        text-align: center;
        font-family: Verdana, Geneva, Tahoma, sans-serif;
        font-size: 18px;
    }
</style>
