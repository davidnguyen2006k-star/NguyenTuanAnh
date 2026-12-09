<!DOCTYPE html>
<html>

<head>
    <link rel="stylesheet" href="style.css">
    <meta charset="UTF-8">
    <title>ATShop99</title>
</head>
<body>
    <header class="header">
        <h1>ATShop99</h1>
        <nav class="menu">
            <a href="#">Trang chủ</a>
            <a href="#">Giới Thiệu</a>
            <a href="#">Mục Sản Phẩm</a>
            <a href="#">Giỏ Hàng Và Thanh toán</a>
            <a href="#">Liên Hệ Và Phản Hồi</a>
        </nav>
        
    </header>

<main>
    <section> 
     <h2>Sản Phẩm Cá Tính </h2>
    <p>ATShop99 cung cấp các sản phẩm chất lượng, giá cả hợp lí, phù hợp với mọi khách hàng.</p>
    <img src="hinhanh/aococ.jpg" alt="Áo Cộc " width="250" height="250">
    <img src="hinhanh/aobasic.jpg" alt="Áo Cộc" width="250" height="250">
    <img src="hinhanh/aotrang.jpg" alt="Áo Cộc" width="250" height="250">
    </section>
<hr>
<section>
<h2 id="featured-title">Sản phẩm nổi bật</h2>
<article class="product">
    <h3>Áo polo trẻ trung</h3>
    <figure>
<img src="hinhanh/aococ.jpg" alt="Áo cộc" width="150" height="150">
<figcaption>Áo polo trẻ trung.</figcaption>
<p>Giá: 200.000 VNĐ</p>
<button class="highlight">Thêm vào giỏ hàng</button>
    </figure>
</article>
<article class="product">
<h3>Áo polo basic</h3>
<figure>
    <img src="hinhanh/aobasic.jpg" alt="Áo Cộc" width="150" height="150">
    <figcaption>Áo polo Basic</figcaption>
    <p>Giá: 250.000 VNĐ</p>
    <button class="highlight">Thêm vào giỏ hàng</button>
</figure>
</article>
<article class="product">
<h3>Áo polo năng động</h3>
<figure>
<img src="hinhanh/aotrang.jpg" alt="Áo Cộc" width="150" height="150">
<figcaption>Áo polo năng động</figcaption>
<p>Giá: 220.000 VNĐ</p>
<button class="highlight">Thêm vào giỏ hàng</button>
</figure>
</article>
</section>
<hr>
<section class="price-list">
<h2>Bảng giá sản phẩm</h2>
<table border="1">
<caption>Bảng giá ATShop99</caption>
<thead>
<tr>
<th>STT</th>
<th>Tên sản phẩm</th>
<th>Đơn giá</th>
<th>Tình trạng</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>Áo polo trẻ trung</td>
<td>200.000 VNĐ</td>
<td>Còn hàng</td>
</tr>
<tr>
<td>1</td>
<td>Áo polo Basic</td>
<td>250.000 VNĐ</td>
<td>Còn hàng</td>
</tr>
<tr>
<td>1</td>
<td>Áo polo năng động</td>
<td>220.000 VNĐ</td>
<td>Còn hàng</td>
</tr>
</tbody>
</table> 
</section>
<hr>
<Section>
<h2>Đặt hàng</h2>
<form>
<p>
    <label>Họ Tên</label>
    <input type="text">
</p>
<p>
    <label>Số điện thoại</label>
    <input type="text">
</p>
<p>
    <label>Email</label>
    <input type="email">
</p>
<p>
    <label>Sản Phẩm</label>
    <select>
<option>Áo polo trẻ trung</option>
<option>Áo polo Basic</option>
<option>Áo polo năng động</option>
    </select>
</p>
<p>
    <label>Số lượng</label>
    <input type="text">
</p>
<p>
    <label>Địa chỉ giao hàng</label>
    <input type="text">
</p>
<p>
    <label>Ghi chú</label>
    <input type="text">
</p>
<p>
    <input type="checkbox"> Tôi đồng ý với các điều khoản và điều kiện của Shop.
</p>
<p> 
    <input type="submit" value="Đặt hàng">
</form>
</Section>
<hr>
<aside>
<h2>Thông tin thêm</h2>
<h3>Danh mục sản phẩm</h3>
<ul>
<li>Thời trang trẻ trung </li>
<li>Thời trang basic </li>
<li>Thời trang năng động </li>
</ul>
<h3>Cách mua hàng</h3>
<ol>
<li>Chọn sản phẩm </li>
<li>Thêm vào giỏ hàng </li>
<li>Điền thông tin đặt hàng </li>
<li>Xác nhận đơn hàng </li>
</ol>
<h3>Thông tin cửa hàng</h3>
<dl>
<dl>
<dd>Thời gian mở</dd>
<dt>08:00 - 22:00</dt>
</dl>
<dl>
<dd>Hình thức</dd>
<dt>Bán hàng trực tiếp và trực tuyến</dt>
</dl>
<dl>
<dd>Giao hàng</dd>
<dt>Toàn quốc</dt>
</dl>
<dl>
<table border="1">
<tr>
<td>Đơn hàng</td>
<td>Phí giao hàng</td>
</tr>
<tr>
<td>Dưới 250.000 VNĐ</td>
<td>25.000 VNĐ</td>
<tr>
<td>Từ 250.000 VNĐ - 500.000 VNĐ</td>
<td>15.000 VNĐ</td>
</tr>
<tr>
<td>Từ 500.000 VNĐ trở lên</td>
<td>Free Ship</td>
</tr>
</table>
</aside>
</main>
<hr>
<footer class="footerr">
    <h2>ATShop99</h2>
<p>Cửa hàng trực tuyến dành cho khách hàng</p>
<h3>Hỗ trợ khách hàng</h3>
<ul>
<li>Hướng dẫn mua hàng</li>
<li>Chính sách đổi trả</li>
<li>Câu hỏi thường gặp</li>
<h3>Liên hệ</h3>
<p>Số điện Thoại: 086446464</p>
<p>Email:anhkk2998@gmail.com</p>
<p>© 2026 ATShop99</p>
</footer>
</body>
</html>
 h1{
    color: rgb(255, 0, 0);
    text-align: center;
}

p {
color: black;
text-align: center;
}

#featured-title{
    color: red;
}


.highlight{
color: red;
padding: 10px;
border: 1px solid blue;
}

.product{
display: inline-block ;
padding: 8px 15px;
border: 2px solid black;
background-color: white;
color: black;
cursor: pointer;
}

.price-list{

    margin-top: 25px;
}

.price-list h2 {
    font-size: 20px;
}

table {
    width: 100%;
    border-collapse: collapse;
}

th, td {
    border: 2px solid black;
    padding: 10px;
    text-align: left;
}

th {
    font-weight: bold;
    background-color: white;
}

.footerr {
    width: 100%;
    border-top: 2px solid black;
    margin-top: 25px;
    padding: 20px;
    text-align: center;
}

.header {
    position: relative;
    height: 80px;
    border-bottom: 1px solid gray;
}

.header h1 {
    position: absolute;
    left: 10px;
    top: 10px;
    margin: 0;
    font-size: 25px;
}

.menu {
    position: absolute;
    right: 10px;
    top: 25px;
}

.menu a {
    text-decoration: none;
    color: blue;
    margin-left: 15px;
}
