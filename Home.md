1) 
"<td> <a href="<c:url value="/viewProduct/${product.id}" />"> <i class ="fa fa-info-circle"></i></a> }"
을 추가하여 표 옆에 info 버튼을 생성

2)
@RequestMapping("/viewProduct/{productId}")
public String viewProducts(@PathVariable int productId, Model model) {
	Productproduct=productService.getProductById(productId);	
	model.addAttribute("product", product);	
	return "viewProduct";
}
프로덕트의 id를 받아와 그 아이디의 프로덕트의 모델을 출력함

3)
<div class="col-md-6">
	<h3>${product.name}</h3>
	<p>Manufacturer : ${ product.manufacturer }</p>
	<p>${product.description}</p>
	<p>Category : ${ product.category }</p>
	<p>${ product.price }원</p>
</div>
출력창

tiles.xml에
  <definition name="viewProduct" extends="base">
    <put-attribute name="title" value="View Product page" />
    <put-attribute name="body" value="/WEB-INF/views/viewProduct.jsp" />
  </definition>
를 추가한다.