---

draft: false

summary: "xxxx"

markup: HTML

---

<html>
<head>
    <meta name="viewport" content="user-scalable=no, width=device-width, initial-scale=1, maximum-scale=1">

    <!-- jQuery -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/2.1.1/jquery.min.js" type="text/javascript"></script>
    
    <!-- nanogallery2 -->
    <link href="https://cdnjs.cloudflare.com/ajax/libs/nanogallery2/2.4.2/css/nanogallery2.min.css" rel="stylesheet"
          type="text/css">
    <script type="text/javascript"
            src="https://cdnjs.cloudflare.com/ajax/libs/nanogallery2/2.4.2/jquery.nanogallery2.min.js"></script>
</head>

<body id = "bg">
<div class="table-custom">

    <!--nanogallery畫廊程式碼-->
    
    <!--每一個畫廊，都要有自己的div id-->
    
    <div id="nanogallery2"></div>

</div>

</body>

<!-- ============================jQuery================================== -->

<script type="text/javascript">
    $("#nanogallery2").nanogallery2({
        // itemsBaseURL: "", // 圖片網址前綴
        thumbnailWidth: "auto", // 縮圖寬度
        thumbnailHeight: 300, // 縮圖高度
        // galleryDisplayMode: "moreButton", // 圖片多於一定數量就顯示More按鈕
        // galleryDisplayMoreStep: 3, // 最多顯示幾行
        viewerGallery: "none", //不在燈箱顯示縮圖,
        imageTransition: "swipe",
        fnThumbnailHover: hoverImage,
        gallerySorting: "random", // 是否開啟圖片隨機排序
        thumbnailLabel: {"position": "onBottom", "displayDescription": false, "titleMultiLine": true},
        galleryFilterTags: 'description',
        viewerToolbar: { // 顯示在燈箱檢視畫面工具列的按鈕
            display: false,
            standard: 'minimizeButton, label',
            minimized: 'minimizeButton, label, fullscreenButton, downloadButton, infoButton'
        },
        viewerTools: { // 顯示在燈箱檢視畫面的按鈕
            topLeft: 'infoButton, label',
            topRight: 'pageCounter, playPauseButton, zoomButton, fullscreenButton, downloadButton, closeButton'
        },
        items: [ // 圖片
            {src: 'https://cdn.skyimg.net/up/2026/1/15/670f3746.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/670f3746.webp', title: '', 'description': '和风 #anime' },
            {src: 'https://cdn.skyimg.net/up/2026/1/15/169ba319.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/169ba319.webp', title: '', 'description': '#anime'},
            {src: 'https://cdn.skyimg.net/up/2026/1/15/f3a2e410.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/f3a2e410.webp', title: '', 'description': '#anime'},
            {src: 'https://cdn.skyimg.net/up/2026/1/15/0d0f08c9.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/0d0f08c9.webp', title: '', 'description': '#anime'},
            {src: 'https://cdn.skyimg.net/up/2026/1/15/c16b817b.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/c16b817b.webp', title: '', 'description': '#anime'},
            {src: 'https://cdn.skyimg.net/up/2026/1/15/e32f5293.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/e32f5293.webp', title: '', 'description': '#anime'},
            {src: 'https://cdn.skyimg.net/up/2026/1/15/124e8951.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/124e8951.webp', title: '', 'description': '#anime'},
            {src: 'https://cdn.skyimg.net/up/2026/1/15/eedd6987.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/eedd6987.webp', title: '', 'description': '#anime'},
            {src: 'https://cdn.skyimg.net/up/2026/1/15/93a9690f.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/93a9690f.webp', title: '', 'description': '#anime'},
            {src: 'https://cdn.skyimg.net/up/2026/1/15/cadeff94.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/cadeff94.webp', title: '', 'description': '#anime'},
            {src: 'https://cdn.skyimg.net/up/2026/1/15/c4ad4b04.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/c4ad4b04.webp', title: '', 'description': '#anime'},
            {src: 'https://cdn.skyimg.net/up/2026/1/15/2daa6a2b.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/2daa6a2b.webp', title: '', 'description': '#anime'},
            {src: 'https://cdn.skyimg.net/up/2026/1/15/3f4200da.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/3f4200da.webp', title: '', 'description': '#anime'},
            {src: 'https://cdn.skyimg.net/up/2026/1/15/4b730f3c.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/4b730f3c.webp', title: '', 'description': '#anime'},
            {src: 'https://cdn.skyimg.net/up/2026/1/15/c1e94399.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/c1e94399.webp', title: '', 'description': '#anime'},
            {src: 'https://cdn.skyimg.net/up/2026/1/15/98094b01.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/98094b01.webp', title: '', 'description': '#anime'},
            {src: 'https://cdn.skyimg.net/up/2026/1/15/93f6d27e.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/93f6d27e.webp', title: '', 'description': '#anime'},
            {src: 'https://cdn.skyimg.net/up/2026/1/15/6f038f41.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/6f038f41.webp', title: '', 'description': '#anime #kaze'},
            {src: 'https://cdn.skyimg.net/up/2026/1/15/5310a621.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/5310a621.webp', title: '', 'description': '#anime #flcl'},
            {src: 'https://cdn.skyimg.net/up/2026/1/15/0b219713.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/0b219713.webp', title: '', 'description': '#anime #kaze'},
            {src: 'https://cdn.skyimg.net/up/2026/1/15/d5d80757.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/d5d80757.webp', title: '', 'description': '#anime #flcl'},
            {src: 'https://cdn.skyimg.net/up/2026/1/15/06c97753.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/06c97753.webp', title: '', 'description': '#anime #flcl'},
            {src: 'https://cdn.skyimg.net/up/2026/1/15/12505798.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/12505798.webp', title: '', 'description': '#anime #cool'},
            {src: 'https://cdn.skyimg.net/up/2026/1/15/cea53c15.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/cea53c15.webp', title: '', 'description': '#anime #flcl'},
            {src: 'https://cdn.skyimg.net/up/2026/1/15/61c86c00.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/61c86c00.webp', title: '', 'description': '#anime #cool'},
             {src: 'https://cdn.skyimg.net/up/2026/1/15/f4360264.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/f4360264.webp', title: '', 'description': '#anime #Showa'},
            {src: 'https://cdn.skyimg.net/up/2026/1/15/32fb94f3.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/32fb94f3.webp', title: '', 'description': '#anime #Showa'},
            {src: 'https://cdn.skyimg.net/up/2026/1/15/540f8eb1.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/540f8eb1.webp', title: '', 'description': '#anime #Showa'},
            {src: 'https://cdn.skyimg.net/up/2026/1/15/341bc1e5.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/341bc1e5.webp', title: '', 'description': '#anime #cool'},
            {src: 'https://cdn.skyimg.net/up/2026/1/15/5049139c.webp', srct: 'https://cdn.skyimg.net/up/2026/1/15/5049139c.webp', title: '', 'description': '#anime #cool'},
            ]
    });
 function hoverImage($thumbnail, item, GOMidx) {
  var bg = document.getElementById("bg");
   bg.style.backgroundImage = "url(" + item.src +")";
   // bg.style.backgroundRepeat  = "no-repeat";
   // bg.style.backgroundPosition = "center";//设置背景图的位置
   // bg.style.backgroundSize = "cover";//设置背景图像的尺寸
}


</script>
<!-- ============================css================================== -->

				HTML
				
					
				
				
						
				
			<style>
    body {
        background-image: url("https://cdn.skyimg.net/up/2026/1/15/670f3746.webp");
/*        background-repeat: no-repeat;*/
        background-position: center;//设置背景图的位置
        background-size: cover;//设置背景图像的尺寸
    }
</style>
<!-- <style>
    .table-custom {
        width: 1000px;
    }

    table {
        width: 100%;
    }
    
    @media screen and (max-width: 600px) {
        .table-custom {
            width: 100%;
        }
    
        table thead {
            display: none;
            overflow-x: auto;
        }
    
        table td {
            display: flex;
            overflow-x: auto;
        }
    
        table td::before {
            content: attr(label);
            font-weight: bold;
            width: 120px;
            min-width: 120px;
            overflow-x: auto;
        }
    }
</style> -->



</html>