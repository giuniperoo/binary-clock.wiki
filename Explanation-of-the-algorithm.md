The algorithm central to the Binary Clock’s display is encapsulated in the `checkBlock` function:

    /**
     * The checkBlock function implements the algorithm
     * that determines whether, given the current time,
     * a block should be activated (i.e. filled in) based
     * on its position.
     *
     * @param timeReading  The reading for hours, minutes or seconds.
     * @param column       The column index.
     * @returns Boolean    Returns true if the block should
     *                     be activated, false otherwise.
     */
    function checkBlock(timeReading, column) {

      var exp = Math.pow(2, column),
          inc;

      for (inc = 0; inc < exp; inc += 1) {
        if ( timeReading % (exp * 2) === (inc + exp) ) {
          return true;
        }
      }

      return false;
    }

The above function can be best understood by examining the following image, which shows how blocks display per column (horizontal layout assumed) over a sequence of intervals.

![Diagram of block sequence](https://github.com/downloads/tgiunipero/binary-clock/binaryClockSequence.png)

A pattern emerges, showing the frequency at which blocks “switch” on and off.  Equations can then be prepared per column:

    column 1:  n % 2 = 1

    column 2:  n % 4 = 2  OR
               n % 4 = 3

    column 3:  n % 8 = 4  OR
               n % 8 = 5  OR
               n % 8 = 6  OR
               n % 8 = 7

    column 4:  n % 16 = 8   OR
               n % 16 = 9   OR
               n % 16 = 10  OR
               n % 16 = 11  OR
               n % 16 = 12  OR
               n % 16 = 13  OR
               n % 16 = 14  OR
               n % 16 = 15

    column 5:  n % 32 = 16  OR
               n % 32 = 17  OR
               n % 32 = 18  OR
               n % 32 = 19  OR
               n % 32 = 20  OR
               n % 32 = 21  OR
               n % 32 = 22  OR
               n % 32 = 23  OR
               n % 32 = 24  OR
               n % 32 = 25  OR
               n % 32 = 26  OR
               n % 32 = 27  OR
               n % 32 = 28  OR
               n % 32 = 29  OR
               n % 32 = 30  OR
               n % 32 = 31

    columns 6:  (you get the idea)

The `checkBlock` function contains two variables:

* `exp` (exponent): represents the column value, i.e. 1, 2, 4, 8, etc.  Each time the function is called, it must perform up to `exp` checks on the current time value.  For example looking at the above equations, up to 2 checks must be performed for column 2, up to 4 checks must be performed for column 3, up to 8 checks must be performed for column 4, and so on.

* `inc` (increment): used to increment the result value for the equation in each check.  Looking at the above equations, the result value always starts with the column value (i.e. the value of `exp`), and increments `exp` number of times.  For example, column 3 starts with the result value of 4, and 4 checks are performed with the result values being 4, 5, 6, and 7.

# Time Complexity

The `checkBlock` function assumes a block is inactive, and returns as soon as a check evaluates to true.  Therefore, best case scenarios run in linear time, such as for column 1 (where only a single check is always performed), or when the value of column 2 is 2, the value of column 3 is 4, the value of column 4 is 8, and so on.  Worst case examples are when the input column index is a high value, and the block is found to be inactive.  For example, when column 6 is evaluated for numbers 0 - 31, the function performs 32 checks before returning false.  Worst case complexity is therefore quadratic ( _O(n^2)_ ).

# Performance

The `checkBlock` function is not called for each block every second.  This would suggest 6 * 3 = 18 calls per second, which would seem rather wasteful considering how infrequently some of the blocks change.  The minute value only updates when the second value is 0;  likewise the hour value only updates when the minute value is 0.  Therefore, the frequency is reduced to normally 6 calls per second.  When the minute value has a chance to update, `checkBlock` is called 12 times, and when the hour value has a chance to update (once every 3,600 seconds), the function is called 18 times.

    // iterate through second blocks
    for (column = 5; column >= 0; column -= 1) {
      updateBlock(2, column);
    }

    // iterate through minute blocks if reading for seconds is 0
    if (BINARYCLOCK.seconds === 0) {
      // update minute reading
      BINARYCLOCK.minutes = BINARYCLOCK.getCurrentTime('m');
      for (column = 5; column >= 0; column -= 1) {
        updateBlock(1, column);
      }

      // iterate through hour blocks if reading for minutes is 0
      if (BINARYCLOCK.minutes === 0) {
        // update hour reading
        BINARYCLOCK.hours = BINARYCLOCK.getCurrentTime('h');
        for (column = 5; column >= 0; column -= 1) {
          updateBlock(0, column);
        }
      }
    }