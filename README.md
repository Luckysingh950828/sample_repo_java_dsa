# sample_repo_c_dsa
This repo will be used only for java dsa purpose
LEETCODE (2124. Check if All A's Appears Before All B's)
solution:-class Solution {
    public boolean checkString(String s) {
        boolean foundb = false;
        for(int i=0;i<s.length();i++){
            if(s.charAt(i)=='b'){
                foundb = true;
            }
            if(s.charAt(i)=='a'&& foundb){
                return false;
            }
          
        }
          return true;
    }
}
