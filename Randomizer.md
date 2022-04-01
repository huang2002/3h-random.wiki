# Randomizer

```ts
/**
 * Type of options of {@link Randomizer}.
 */
type RandomizerOptions = Partial<{
    /**
     * Randomization seed.
     * @default Date.now()
     */
    seed: number;
    /**
     * Initial position in the random sequence.
     * (Starts from zero.)
     * @default 0
     */
    cursor: number;
    /**
     * Randomization coefficient.
     * (next = (a * prev + b) % m)
     * @default 1 << 20
     */
    m: number;
    /**
     * Randomization coefficient.
     * (next = (a * prev + b) % m)
     * @default 9
     */
    a: number;
    /**
     * Randomization coefficient.
     * (next = (a * prev + b) % m)
     * @default 7
     */
    b: number;
}>;

/**
 * Class of seedable randomizers.
 */
class Randomizer {

    /**
     * Constructor of {@link Randomizer}.
     */
    constructor(options?: RandomizerOptions);

    /**
     * Randomization seed.
     */
    seed: number;

    /**
     * Current position in the random sequence.
     */
    cursor: number;

    /**
     * Randomization coefficient.
     * (next = (a * prev + b) % m)
     */
    m: number;

    /**
     * Randomization coefficient.
     * (next = (a * prev + b) % m)
     */
    a: number;

    /**
     * Randomization coefficient.
     * (next = (a * prev + b) % m)
     */
    b: number;

    /**
     * Get a random float in range [min, max).
     * By default, `min === 0` and `max === 1`.
     */
    float(): number;

    /**
     * Get a random float in range [min, max).
     * By default, `min === 0` and `max === 1`.
     */
    float(min: number, max: number): number;

    /**
     * Get a random integer in range [min, max).
     * By default, `min === 0` and `max === 100`.
     */
    integer(): number;

    /**
     * Get a random integer in range [min, max).
     * By default, `min === 0` and `max === 100`.
     */
    integer(min: number, max: number): number;

    /**
     * Get a random boolean,
     * where the probability of `true` is 0.5 by default.
     * (Returns `this.float() < trueProbability`.)
     */
    boolean(trueProbability?: number): boolean;

    /**
     * Get a random string.
     * (Returns `this.float().toString(radix).slice(2)`.)
     */
    string(radix?: number): string;

    /**
     * Get a random element in the given array.
     */
    choice<T>(choices: ArrayLike<T>): T;

    /**
     * Reset the randomizer.
     */
    reset(seed?: number, cursor?: number): this;
}
```
