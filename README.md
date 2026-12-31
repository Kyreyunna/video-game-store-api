# Video Game Store

An app that is the back-end of a **video game store's website**. It is responsible for the communication between the database of products, and the actual website that is displayed for customers and admins to see. And admins are able to customize the website by managing products and categories so that users can see the products that they're looking for and filter them.

## Features

- Admins are able to update, delete, and add any products or categories to the website.
- Users can see all the products and the products in the category they choose.
- Users can search by category, price range and subcategory.
- Users and admins can use a password and username to log in to the website.

## My contributions

- Built the categories controller
- Fixed a search bug that hid products that weren't featured
- Fixed a bug where stock wasn't saved on product updates

## How to run it

1. Use the database script for the video game store and run it in Workbench
2. Set the DB_PASSWORD
3. Open the project in IntelliJ
4. Run `ECommerceApplication.java`
5. Open the client project's `index.html` in your browser from IntelliJ
6. Search for any product you would like using the filters for the price or the categories

## Interesting code
The bug 2 was fixed by adding a line of code that will ensure that the stock value is saved when updating a product. Before the fix, the admin was not able to change a products stock. 

```java
  public Product update(int productId, Product product)
{
    Product existing = productRepository.findById(productId).orElseThrow();
    existing.setName(product.getName());
    existing.setPrice(product.getPrice());
    existing.setCategoryId(product.getCategoryId());
    existing.setDescription(product.getDescription());
    existing.setSubCategory(product.getSubCategory());
    existing.setFeatured(product.isFeatured());
    //set stock so that it is saved in the update
    existing.setStock(product.getStock());
    existing.setImageUrl(product.getImageUrl());
    return productRepository.save(existing);
}
```

## Screenshot
![The website](images/website.png)
![The tests passing](images/test-0.png)
![The tests passing](images/test-1.png)
![The tests passing](images/test-2.png)
![The code fix](images/bug-2.png)

## Future Versions
* **Shopping Cart**: The shopping cart has one row per product in a user's cart. The website will have the whole cart back, every time, with each product's details and the totals
* **Profile**: The profile has one row per user, made when they register.
* **Checkout**: The website will save an order, then one line item per product.

## Author

**Kyreyunna Haugabook**, Year Up Java Academy