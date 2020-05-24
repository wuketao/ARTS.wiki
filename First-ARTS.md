Welcome to the ARTS wiki!

This is the first ARTS.

# Algorithm: Two Sum  

Given an array of integers, return indices of the two numbers such that they add up to a specific target.

You may assume that each input would have exactly one solution, and you may not use the same element twice.

Example:

    Given nums = [2, 7, 11, 15], target = 9,

    Because nums[0] + nums[1] = 2 + 7 = 9,
    return [0, 1].

## My solution:

    class Solution {
    public:
        vector<int> twoSum(vector<int>& nums, int target) {
            unordered_map<int, int> nums_index;
            for (int i = 0; i < nums.size(); ++i)
                nums_index[nums[i]] = i;
            
            for (int i = 0; i < nums.size(); ++i) {
                int complement = target - nums[i];
                if (nums_index.find(complement) != nums_index.end() && 
                    nums_index[complement] != i)
                    return vector<int>{i, nums_index[complement]};
            }
            
            throw domain_error("can't find two numberssuch that they add up to the target");
        }
    };


