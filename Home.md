Welcome to the HTMLParser wiki!

**Getting Started**

## Functions
**GetSubstitutedString()** - returns the substituted string or an App\Custom\Error

## Using the package

## Creating your HTML Page
To use this package you need an html page. This can be a physical html file or the html string. Values that must be substituted on the HTML should be enclosed inside curly brackets. Although, you can use any character to enclose the values or not enclose them at all, enclosing them ensures that these values are as unique as possible and you do not have a duplication of values and end up changing the wrong values. **Always remember that however you're going to define your substitutable values, they need to match the keys in your dataset**. This package can also be used to substitute a normal string that is not html string. Below is a basic html page we're going to use:

```
<!DOCTYPE html>
<html>
<head>
    <style>
        table {
            font-family: arial, sans-serif;
            border-collapse: collapse;
            width: 100%;
        }
        td,
        th {
            border: 1px solid #dddddd;
            text-align: left;
            padding: 8px;
        }
        tr:nth-child(even) {
            background-color: #dddddd;
        }
    </style>
</head>
<body>
    <h2>User: {user.name}</h2>
    <table>
        <tr>
            <th>Client</th>
            <th>Name</th>
            <th>Balance</th>
        </tr>
        <%=list dataset="clients"
            <tr>
                <td align="left">{client.id}</td>
                <td>{client.name}</td>
                <td>R{client.balance}</td>
            </tr>
        =%>
    </table>
</body>
</html>
```

### The HTML explained

**Substituting strings** - 
For any values that needs to be substituted, they're enclosed in curly brackets and matches the keys in $data array which will be explained below. In the HTML above, {user.name} is a string that is going to be substituted from the given $data array. 

**Substituting lists** - 
Lists can be populate on the html using the following:
* <%=list dataset="clients" --YOUR CONTENT GOES HERE-- =%>
* <%=dataset.map("clients") -YOUR CONTENT GOES HERE-- =%>
* <%=foreach("clients") -YOUR CONTENT GOES HERE-- =%>
* <%=for("clients") -YOUR CONTENT GOES HERE-- =%>

### Populating a list using list dataset
```
<ul>
    <%=list dataset="products"
    <li>{products.name} {products.desc}</li>
    =%>
</ul>
 ```

### Populating a list using dataset.map()
 ```
<ul>
    <%=dataset.map("products")
    <li>{products.name} {products.desc}</li>
    =%>
</ul>
 ```

### Populating a list using foreach()
 ```
<ul>
    <%=foreach("products")
    <li>{products.name} {products.desc}</li>
    =%>
</ul>
 ```

### Populating a list using for()
 ```
<ul>
    <%=for("products")
    <li>{products.name} {products.desc}</li>
    =%>
</ul>
 ```

This means this section will use a list called 'clients' from the dataset to populate the section. This is equivalent to:

```
<?php

foreach ($clients as $client)
{
    echo '<tr>
                <td align="left">'.$client['id'].'</td>
                <td>'.$client['name'].'</td>
                <td>'.$client['balance'].'</td>
            </tr>';
}
?>
```

View the documentation [here](https://permanentlink.co.za/HTMLParser/documentation/)

## Parsing the HTML

```
require 'HTMLParser/HTMLParser.php';

// build your dataset (an array). The keys of the array must be enclosed inside curly brackets and needs to match the values on your html page.
// in the dataset below, the '{user.name}' matches the string on the html above, therefore, when substituted it will be 'Yung'
// the 'clients' holds an array of arrays which will be used to populate <%=list dataset="clients" =%>, the values within this section in curly brackets are substitutable and matches the keys in the arrays in 'clients'
$data = array ('{user.role}' => 'admin', '{user.name}' => 'Yung', 
'clients' => array 
(
   array ('{client.name}' => 'Yung Cet 1', '{client.id}' => '12341', '{client.balance}' => '10'),
   array ('{client.name}' => 'Yung Cet 2', '{client.id}' => '12342', '{client.balance}' => '55'),
   array ('{client.name}' => 'Yung Cet 3', '{client.id}' => '12343', '{client.balance}' => '-100'),
   array ('{client.name}' => 'Yung Cet 4', '{client.id}' => '12344', '{client.balance}' => '0')
);

// after building the dataset, now we can parse the html and pass the $data
$htmlparser = new App\Custom\HTMLParser (file_get_contents ('index.html'), $data);
$htmlstring = $htmlparser->GetSubstitutedString(); // get the parsed html string

// check for errors
if (App\Custom\Error::IsAnError ($htmlstring))
{
    // handle error
    die ($htmlstring->GetError()); // gets error message
    // $htmlstring->GetCode(); // gets error code
}

echo $htmlstring; // display the string
```

## Adding PHP Code

PHP code can be added as below (All values in curly brackets will be substituted from the given $data). Always add a 'return statement' for the string to be returned:

```
<!--php-code
    return ('{clients.total}' > 0) ? '<h2>List of Clients {clients.total}</h2>' : '<h2>No Records!</h2>';
endcode-->
```

The code above will return ```<h2>List of Clients {clients.total}</h2>``` if {clients.total} is greater than 0, else it will return ```<h2>No Records!</h2>```. This can also be written as:

```
<!--php-code
    $MESSAGE = ('{clients.total}' > 0) ? '<h2>List of Clients {clients.total}</h2>' : '<h2>No Records!</h2>';
    return $MESSAGE;
endcode-->
```

Or,

```
<!--php-code
     $MESSAGE = '';
     if ('{clients.total}' > 0){
         $MESSAGE = '<h2>List of Clients {clients.total}</h2>';
     }else{
         $MESSAGE = '<h2>No Records!</h2>';
     }

     return $MESSAGE; // always add a return statement
endcode-->
```

It does not matter how you write your PHP Code, as long an it is a valid PHP Code. Additionally, you can also add PHP code inside a <%=list dataset="yourarray" =%> to add logic.

```
<table>
    <tr>
        <th>Client</th>
        <th>Name</th>
        <th>Balance</th>
    </tr>
    <%=list dataset="clients"
         <!--php-code
        return ({client.balance} > 0) 
            ? '<tr class="class">
                <td align="left">{client.id}</td>
                <td>{client.name}</td>
                <td>R{client.balance}</td>
                </tr>' 
            : '';
        endcode-->
    =%>
</table>
```

PHP should be enclosed inside ```<!--php-code endcode-->```. 

**More examples:**

Showing notifications

```
<!--php-code 
if ('{error.notification}' !== '')
{
     return '<div class="alert alert-danger alert-dismissible bg-danger text-white border-0 fade show" role="alert">
		<button type="button" class="close" data-dismiss="alert" aria-label="Close">
		   <span aria-hidden="true">×</span>
		</button>
		<strong>Error - </strong> {error.notification}
	     </div>';
} 
endcode-->

<!--php-code 
if ('{registration.success}' !== '')
{
      return '<div class="alert alert-success" role="alert">
		<strong>Success - </strong> {registration.success}
	      </div>';
} 
endcode-->
```

Showing content based on user role:

```
<!--php-code 
	if ('{user.role}' === 'admin') 
	{
	    return '<li class="sidebar-item"> <a class="sidebar-link sidebar-link" href="#"
		aria-expanded="false"><i data-feather="home" class="feather-icon"></i><span
			class="hide-menu">Dashboard</span></a></li>
		<li class="list-divider"></li>
		<li class="nav-small-cap"><span class="hide-menu">Staff</span></li>

		<li class="sidebar-item"> <a class="sidebar-link" href=""
				aria-expanded="false"><i data-feather="tag" class="feather-icon"></i><span
					class="hide-menu">Staff List 
				</span></a>
		</li>';
	}
endcode-->

<!--php-code 
	if ('{user.role}' === 'staff') 
	{
	    return '<li class="sidebar-item"> <a class="sidebar-link sidebar-link" href="#"
		aria-expanded="false"><i data-feather="home" class="feather-icon"></i><span
			class="hide-menu">Dashboard</span></a></li>
		<li class="list-divider"></li>
		<li class="nav-small-cap"><span class="hide-menu">Sellers</span></li>

		<li class="sidebar-item"> <a class="sidebar-link" href=""
				aria-expanded="false"><i data-feather="tag" class="feather-icon"></i><span
					class="hide-menu">Sellers List 
				</span></a>
		</li>';
	}
endcode-->
```