
// export function getWeirdNumberIndex(input, { odds, evens } = { odds: [], evens: [] }) {
//   const numbers = String(input).split(' ').map(Number);
//   numbers.forEach((item, index) => (item % 2 !== 0 ? odds.push(index) : evens.push(index)));
//   const getResult = (a, b) => (!numbers.includes(NaN) && a.length === 1 && b.length > 1 ? a[0] : undefined);
//   return odds.length === 1 ? getResult(odds, evens) : getResult(evens, odds);
// }

export function getWeirdNumberIndex(input) {
  const numbers = String(input).split(' ').map(Number);
  const { odds, evens } = { odds: [], evens: [] };
  numbers.forEach((item, index) => (item % 2 !== 0 ? odds.push(index) : evens.push(index)));
  const isOdd = !numbers.includes(NaN) && odds.length === 1 && evens.length > 1;
  const isEven = !numbers.includes(NaN) && evens.length === 1 && odds.length > 1;
  return isOdd ? odds[0] : isEven ? evens[0] : undefined;
}

// export function getWeirdNumberIndex(input) {
//   const indexedArray = String(input)
//     .split(' ')
//     .map((value, index) => [Number(value), index]);
//   const oddArray = indexedArray.filter(item => item[0] % 2 === 0);
//   const evenArray = indexedArray.filter(item => item[0] % 2 !== 0);
//   const hasError = indexedArray.indexOf(NaN) !== -1;
//   const isOdd = oddArray.length === 1 && evenArray.length > 1;
//   const isEven = evenArray.length === 1 && oddArray.length > 1;
//   return hasError ? undefined : isOdd ? oddArray[0][1] : isEven ? evenArray[0][1] : undefined;
// }

// export function getWeirdNumberIndex(input) {
//   // if (!(typeof input === 'string')) {
//   //   return;
//   // }
//   const { oddArray, evenArray } = { oddArray: [], evenArray: [] };
//   const hasError = String(input)
//     .split(' ')
//     .some((value, index) => {
//       Number(value) % 2 === 0 ? evenArray.push(index) : oddArray.push(index);
//       return isNaN(Number(value));
//     });
//   const isOdd = oddArray.length === 1 && evenArray.length > 1;
//   const isEven = evenArray.length === 1 && oddArray.length > 1;
//   return hasError ? undefined : isOdd ? oddArray[0] : isEven ? evenArray[0] : undefined;
// }

// export function getWeirdNumberIndex(input) {
//   if (!(typeof input === 'string')) {
//     return;
//   }
//   const oddArray = [];
//   const evenArray = [];
//   const hasError = input.split(' ').some((item, index) => {
//     const numberItem = Number(item);
//     if (numberItem % 2 === 0) {
//       evenArray.push(index);
//     } else {
//       oddArray.push(index);
//     }
//     return isNaN(numberItem);
//   });
//   const isOdd = oddArray.length === 1 && evenArray.length > 1;
//   const isEven = evenArray.length === 1 && oddArray.length > 1;
//   return !hasError && isOdd ? oddArray[0] : !hasError && isEven ? evenArray[0] : undefined;
// }

// export function getWeirdNumberIndex(input) {
//   if (!(typeof input === 'string')) {
//     return;
//   }
//   const result = {
//     evenCount: 0,
//     oddCount: 0
//   };
//   const hasError = input.split(' ').some((item, index) => {
//     const numberItem = Number(item);
//     const isEven = numberItem % 2 === 0;
//     result.evenCount = isEven ? result.evenCount + 1 : result.evenCount;
//     result.oddCount = !isEven ? result.oddCount + 1 : result.oddCount;
//     result.firstEven = isEven && result.firstEven === undefined ? index : result.firstEven;
//     result.firstOdd = !isEven && result.firstOdd === undefined ? index : result.firstOdd;
//     return isNaN(numberItem);
//   });
//   if (hasError) {
//     return;
//   }
//   const isOdd = result.oddCount === 1 && result.evenCount > 1;
//   const isEven = result.evenCount === 1 && result.oddCount > 1;
//   return isOdd ? result.firstOdd : isEven ? result.firstEven : undefined;
// }
