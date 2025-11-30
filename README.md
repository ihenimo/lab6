<!DOCTYPE html> 
<html lang="en"> 
<head> 
<meta charset="UTF-8"> 
<meta name="viewport" content="width=device-width, initial-scale=1.0"> 
<title>CSS Grid Layout</title> 
<style> 
  body { 
    display: flex; 
    align-items: center; 
    justify-content: center; 
    height: 100vh; 
    margin: 0; 
    font-family: Arial, sans-serif; 
    background-color: #f5f5f5; 
  } 
 
  .grid-container { 
    display: grid; 
    grid-template-columns: 1fr 1fr; 
    grid-template-rows: auto auto auto auto; 
    grid-template-areas: 
      "wide-block1 wide-block2"
      "lower-block lower-block" 
      "big-block ."
      ". footer"; 
    gap: 15px; 
    width: 90%; 
    max-width: 1200px; 
  } 
 
  .item1 { 
    grid-area: wide-block1; 
    background-color: #A1E8AF; 
    width: 70%;
    justify-self: start;
  } 
  .item2 { 
    grid-area: wide-block2; 
    background-color: #FFE156; 
    width: 70%;
    justify-self: start;
    margin-left: -150px; 
  } 
  .item3 { 
    grid-area: big-block; 
    background-color: #FFB6B9; 
    height: 200px; 
    width: 50%; 
    justify-self: start; 
  } 
  .item4 { 
    grid-area: lower-block; 
    background-color: #FF9F1C; 
    width: 73%;
    justify-self: start;
  } 
  .item5 { 
    grid-area: footer; 
    background-color: #4D96FF; 
    margin-top: 30px; 
    margin-left: auto;
    width: 220px;
    padding-left: 40px;
    padding-right: 40px;
  } 
 
  .grid-item { 
    display: flex; 
    align-items: center; 
    justify-content: center; 
    color: white; 
    font-size: 1.5em; 
    font-weight: bold; 
    border-radius: 8px; 
    padding: 20px; 
    min-height: 80px; 
  } 
</style> 
</head> 
<body> 
 
<div class="grid-container"> 
  <div class="grid-item item1">Широкий блок</div> 
  <div class="grid-item item2">Во всю ширину</div> 
  <div class="grid-item item4">Нижний блок</div> 
  <div class="grid-item item3">Большой блок</div> 
  <div class="grid-item item5">Футер</div> 
</div> 
 
</body> 
</html>
