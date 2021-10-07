1.
> while(!stack.isEmpty) {
>
> E value1 = stack.pop();
>
> E value2 = stack.pop();
>
> if(value1.compareTo(value2) < 0) {
>
> tmpStack.push(value2);
>
> value2 = stack.pop();
>
> }
>
> else if (value1.compareTo(value2) = 0) {
>
> tmpStack.push(value2);
>
> value2 = stack.pop();
>
> }
>
> else if (value1.compareTo(value2) > 0) {
>
> tmpStack.push(value1);
>
> value1 = value2;
>
> value2 = stack.pop();
>
> }