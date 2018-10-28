**In this section i am displaying the cart**
Displaying cart
---------------
**carts/home.html**

```html
{% extends 'base.html'%}

{% block content%}
    <h2>Cart</h2>
    {% if cart.products.exists %}
        <table class="table table-striped">
            <thead>
              <tr>
                <th scope="col">#</th>
                <th scope="col">Product Name</th>
                <th scope="col">Product Price</th>
              </tr>
            </thead>
            {% for product in cart.products.all %}
            <tbody>
              <tr>
                <th scope="row">{{forloop.counter}}</th>
                <td><a href="{{product.get_absolute_url}}">{{product.title}}</a><small><a href="">  Remove?</a></small></td>
                <td>{{product.price}}</td>
              </tr>
            {%endfor%}
              <tr>
                <td colspan="2"></td>
                <td><b>Subtotal </b>{{cart.subtotal}}</td>
              </tr>
              <tr>
                <td colspan="2"></td>
                <td><b>Total </b>{{cart.total}}</td>
              </tr>
            </tbody>
        </table>
    {%else%}
        <p class="lead">Cart empty</p>
    {%endif%}
{%endblock%}
```
Passing cart context through cart_home view
-------------------------------------------
**carts/views.py**
```python
from django.shortcuts import render, redirect
from .models import Cart

from products.models import Product
# Create your views here.

# method for create a cart for user.

def cart_home(request):
    cart_obj, new_obj = Cart.objects.new_or_get(request)
    context = {
        "cart" : cart_obj,
    }
    return render(request, 'carts/cart_home.html', context)

# Update view for cart
def cart_update(request):
    print(request.POST)
    # getting the product_id which is sent from the update_cart.html
    product_id  = request.POST.get('product_id')

    # if the product_id is not none then we taking it to product_obj
    if product_id is not None:
        try:
            product_obj = Product.objects.get(id=product_id)
        except DoesNotExist:
            print("product not exists")
            return redirect("cart:home")   # if product is not exists simply just redirect to home
        cart_obj, new_obj = Cart.objects.new_or_get(request)    # we also added this line to products view on get_context_data so that we can add cart to specific product

        # if the product_obj is exists in cart than we can remove
        if product_obj in cart_obj.products.all():
            cart_obj.products.remove(product_obj)
        # if the product_obj is exists in cart than we can add it
        else:
            cart_obj.products.add(product_obj)
        #return redirect(product_obj.get_absolute_url())
    return redirect("cart:home")
```
**In this portion i just updated this method**
```python
def cart_update(request):
    print(request.POST)
    # getting the product_id which is sent from the update_cart.html
    product_id  = request.POST.get('product_id')
```