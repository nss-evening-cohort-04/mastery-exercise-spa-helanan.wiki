`    (function () {
     var container = document.getElementsById('container');

     if (container) {
     var script = document.createElement('script');
     script.type = 'text/javascript';
     script.src = chrome.extension.getURL('detector.js');

`   var carCards = document.createElement('inventoryDiv');
    carCards.make = 'chromesniffer';
    carCards.model = 'chromesniffer_meta';
    carCards.year = '';
    carCards.price = '';
    carCards.description = '';
    head.appendChild(inventoryDiv);
    head.appendChild(script);`