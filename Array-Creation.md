# Array Creation

TMultiArray accepts open array for initialization.
```pascal
var
  M: TMultiArray;

begin
  M := [1, 2, 3, 4, 5, 6];
  M := M.Reshape([2, 3]); // reshape the array with as desired
end.
```