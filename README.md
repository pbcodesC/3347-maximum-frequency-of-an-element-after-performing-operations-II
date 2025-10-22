# 3347-maximum-frequency-of-an-element-after-performing-operations-II
class Solution {
public:
    int maxFrequency(vector<int>& nums, int k, long long numOperations) {
        sort(nums.begin(), nums.end());
        int n = nums.size();
        long long res = 0, j = 0, total = 0;

        for (int i = 0; i < n; ++i) {
            if (i > 0) total += 1LL * (nums[i] - nums[i - 1]) * (i - j);

            while (total > 1LL * k * numOperations) {
                total -= nums[i] - nums[j];
                ++j;
            }

            res = max(res, (long long)(i - j + 1));
        }

        return (int)res;
    }
};

