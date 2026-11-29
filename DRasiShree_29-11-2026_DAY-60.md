CODE: Replacement
```cpp
#include<bits/stdc++.h>
using namespace std;
int main(){
    int n;
    cin>>n;
    int a[n];
    for(int i=0;i<n;i++) cin>>a[i];
    sort(a,a+n);
    if(a[n-1]==1){
        for(int i=0;i<n-1;i++) cout<<a[i]<<" ";
        cout<<2;
    }
    else{
        cout<<1<<" ";
        for(int i=0;i<n-1;i++) cout<<a[i]<<" ";
    }
}
```
<img width="895" height="337" alt="image" src="https://github.com/user-attachments/assets/048372bf-3fc8-41ff-88cf-78b9f31c4990" />
