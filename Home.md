python has 5 standard data type : Number String List Dictionary Tuples

List[2:3] 2 index is inclusive and 5 exclusive

"Anuj" + str(123) to join string and int. similarly we have int() float()

a=[2+4,"adf"*2] is correct  

suppose there are two list x and y ...and you write

x=y

then anychange  made to one will reflect to other

x=list(y)

now you are giving copy of y so no worries 

numerical python => numpy

a=np.array([2,'3']) if one element is string all will change to string is call coercing

True==1 and False==0

for x in np.nditer(my_array) :

np.array([list1,list2,list3]) all the list will form column

for key,value in my_dict.items():

global and nonlocal keyword

for lab, val in df.iterrows():

df[1] will return series d[[1]] will return dataframe

def func(n):

  def inner(x):

      return x**n

 return inner

so the scope in which variable are searched are first local then enclosing function(if the functino is enclosed in another function as shown above) then global then builtins this is known as LEGB rule


