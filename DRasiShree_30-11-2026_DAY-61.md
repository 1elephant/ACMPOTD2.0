CODE: punctuations
```cpp
#include<bits/stdc++.h>
using namespace std;
int main(){
    string s;
    getline(cin,s);
    string ans="";
    for(int i=0;i<s.length();i++){
        if(isalpha(s[i])){
            ans+=s[i];
        }
        else if(s[i]==' '){
            if(!ans.empty() && ans.back()!=' '){
                ans+=' ';
            }
        }
        else{
            while(!ans.empty() && ans.back()==' '){
                ans.pop_back();
            }
            ans+=s[i];
            ans+=' ';
        }
    }
    if(!ans.empty() && ans.back()==' '){
        ans.pop_back();
    }
    cout<<ans<<endl;
}
```
<img width="894" height="453" alt="image" src="https://github.com/user-attachments/assets/c9af0985-b86a-4ea2-86e6-dbb2743b78a4" />
