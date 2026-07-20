# longest-valid-parentheses
# Java solution using stack
import java.util.*;

public class Main {

    public static int longestValidParentheses(String s) {
        Stack<Integer> stack = new Stack<>();
        stack.push(-1); // starting point
        int max = 0;

        for (int i = 0; i < s.length(); i++) {

            if (s.charAt(i) == '(') {
                stack.push(i);
            } else {
                stack.pop();

                if (stack.isEmpty()) {
                    stack.push(i); // reset base
                } else {
                    int len = i - stack.peek();
                    if (len > max) {
                        max = len;
                    }
                }
            }
        }

        return max;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        String s = sc.nextLine();

        int ans = longestValidParentheses(s);
        System.out.println(ans);

        sc.close();
    }
}